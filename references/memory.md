# Memory: allocations, page faults, zero-copy files

## Prove the hot path doesn't allocate

A counting global allocator in an integration test makes "allocation-free" a check that fails, not just a claim. `#[global_allocator]` applies to the whole binary, so give it its own file in `tests/`:

```rust
// tests/hot_path_allocs.rs
use std::alloc::{GlobalAlloc, Layout, System};
use std::cell::Cell;

struct Counting;

thread_local! {
    // Per thread, so tests running in parallel don't count each other's allocations.
    static ALLOCS: Cell<u64> = const { Cell::new(0) };
}

unsafe impl GlobalAlloc for Counting {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        ALLOCS.with(|n| n.set(n.get() + 1));
        // SAFETY: same contract as the caller's.
        unsafe { System.alloc(layout) }
    }
    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout) {
        // SAFETY: same contract as the caller's.
        unsafe { System.dealloc(ptr, layout) }
    }
    unsafe fn realloc(&self, ptr: *mut u8, layout: Layout, new_size: usize) -> *mut u8 {
        ALLOCS.with(|n| n.set(n.get() + 1));
        // SAFETY: same contract as the caller's.
        unsafe { System.realloc(ptr, layout, new_size) }
    }
}

#[global_allocator]
static GLOBAL: Counting = Counting;

fn allocs() -> u64 {
    ALLOCS.with(Cell::get)
}

#[test]
fn steady_state_does_not_allocate() {
    let (mut engine, events) = setup(); // allocate freely here
    for event in &events[..1_000] {
        engine.on_event(*event); // warm-up: buffers reach their working size
    }
    let before = allocs();
    for event in &events[1_000..] {
        engine.on_event(*event);
    }
    assert_eq!(allocs() - before, 0, "the hot path allocated");
}
```

If the test fails, run it under `heaptrack` or put a breakpoint on `alloc` to find the call site. The [`dhat`](https://docs.rs/dhat) crate can do the same in testing mode, with backtraces.

## Where allocations hide

- **Growth:** `Vec`/`VecDeque`/`BinaryHeap`/`HashMap` growing past capacity. Amortized growth is still a spike when it happens.
- **Strings:** `format!`, `to_string`, `String` clones, error types that build a `String`.
- **Iterators and closures:** `collect()` into a new collection; boxed closures; `Box<dyn Trait>` made per event.
- **Shared ownership:** `Arc::new` / `Rc::new` per event.
- **Output that grows with the run:** an equity curve, a list of fills, a log. When the final count is known or bounded up front, `reserve` it. When it isn't, accept that growth is amortized but rare, or hand records to another thread.

Patterns that avoid them:
- `Vec::with_capacity(bound)` at startup.
- `clear()` and reuse, or `std::mem::take` and put back.
- `ArrayVec<T, N>`, or `[T; N]` used as a ring buffer with a wrapping index.
- Interned ids instead of strings.

## Page faults

The OS maps memory lazily, so the first touch of every 4 KiB page faults:
- **Minor fault:** sub-µs to µs, plus zeroing the page.
- **Major fault:** ms, because it reads from disk.

A fresh 1 GiB buffer means about 262k faults wherever it's first written. Move them to startup:

- **mmap'd files:**
  - `unsafe { memmap2::MmapOptions::new().populate().map(&file)? }` uses `MAP_POPULATE` on Linux: everything is faulted in at map time, so opening is slower and reading has no faults.
  - `mmap.advise(memmap2::Advice::Sequential)` makes the kernel read ahead aggressively for one front-to-back pass.
  - `Advice::WillNeed` starts readahead now.
- **Heap buffers:** write to every page once at startup. `vec![0; n]` may get lazily-zeroed pages from `calloc`, which fault on first write anyway.
- **Live machines:**
  - `libc::mlockall(libc::MCL_CURRENT | libc::MCL_FUTURE)` keeps pages resident and prefaults future mappings. It needs `RLIMIT_MEMLOCK`.
  - Transparent huge pages cut TLB misses on big arrays, but background compaction can add spikes. Live setups often set THP to `madvise` and opt in per region.
- **Check:** look at `perf stat -e page-faults,major-faults` and confirm the count doesn't grow with run length.

## Zero-copy fixed-size records

```rust
use bytemuck::{Pod, Zeroable};

#[repr(C)]
#[derive(Clone, Copy, Debug, Pod, Zeroable)]
pub struct Rec {
    pub ts: i64,  // ns since epoch
    pub px: i64,  // fixed-point 1e-9
    pub qty: i64,
}
const _: () = assert!(size_of::<Rec>() == 24);

// File: [header: H bytes][Rec][Rec]...
fn records(map: &[u8], header: usize) -> &[Rec] {
    let body = &map[header..];
    let whole = body.len() - body.len() % size_of::<Rec>(); // drop a torn tail
    bytemuck::cast_slice(&body[..whole])
}
```

Things that bite:

- **Padding.** `#[derive(Pod)]` rejects structs with padding. Order fields largest first, or add explicit `_pad: [u8; N]` fields. Padding bytes would also leak uninitialized memory into files.
- **Alignment.** An mmap starts page-aligned, so the header length must be a multiple of `align_of::<Rec>()`. If it isn't, `cast_slice` panics. When the layout comes from outside, use `try_cast_slice` and return an error. Use `bytemuck::pod_read_unaligned` for single records read from arbitrary byte buffers.
- **Torn tails.** A crash mid-append leaves part of a record. Readers ignore the partial record. Writers truncate it before they append again.
- **Endianness.** Records are native-endian. That's fine for local caches. Put a magic number, version and record size in the header, so a file from another layout is refused instead of misread.
- **Writers and mapped readers.** A mapping's length is fixed when it's made, so readers see the prefix that existed then.
  - **Appending** is safe.
  - **Rewriting bytes in place** is visible to mapped readers mid-read.
  - **Truncating** a file someone has mapped makes their next access past the new end raise **SIGBUS**, which kills the process.
  - **Safe pattern:** append-only for growth. For any rewrite, write a new file and `rename` it over the old one; existing maps keep the old inode.
- **Validate on open.** A file is input. Check magic, version, record size and any other parameters (interval, schema) before casting.
