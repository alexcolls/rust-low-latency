---
name: rust-low-latency
description: Make Rust hot paths fast and predictable, for event loops, trading and market-data engines, backtest replay, order books, ring buffers between threads, and mmap'd time-series stores. Covers keeping the per-event path free of allocations, locks, syscalls and page faults; cache-friendly layout and false sharing; thread pinning and SPSC queues; zero-copy reads with bytemuck/memmap2; and measuring tail latency (p99/p99.9, coordinated omission) instead of averages. Use it whenever the user wants Rust code faster, lower-latency, less jittery or higher-throughput, or mentions events/sec, latency, p99, spikes, benchmarks, profiling, flamegraphs, allocations in a loop, atomics shared between threads, or core pinning, even if they never say "low latency".
---

# Rust low latency

Low latency means the per-event path does a small, bounded amount of work every time, and you can show it with a number. A fast average isn't enough. The common causes of slowness and jitter are the allocator, locks, syscalls, page faults, and cache lines that two cores fight over. Most wins come from moving those off the hot path, not from clever code on it.

General Rust performance rules (`with_capacity`, inlining, LTO, atomic orderings, iterators over indexing) live in the `rust-skills` skill if it's installed: see its `perf-`, `opt-`, `mem-` and `conc-` rules. This skill covers only what's specific to latency.

## Workflow

1. **Find the hot path and its budget.** Name the function that runs for every event (message, tick, bar, order) and say how often it runs. Everything it calls is hot. Everything else (startup, config, reports, shutdown) is cold and can stay plain. Decide which metric matters:
   - **Throughput** (events/s): offline replays and backtests.
   - **Latency** (input to output, as a distribution): live paths.

   They're measured differently.
2. **Get a baseline with the project's own harness.** Look for one first: a `bench` subcommand, a `benches/` directory, criterion, or a perf script. Run it in release on a quiet machine, twice, and write the numbers down. If there's none, add the smallest one that fits (see [references/measuring.md](references/measuring.md)).
3. **Profile before changing code.** Use `perf stat` for the shape (IPC, cache misses, page faults, branch misses) and `perf record` or `cargo flamegraph` to see where time goes. Without a profile, it's easy to spend a day on SIMD while the allocator takes half the time.
4. **Change one thing and re-run the same command.** Keep the change only if the number moved by more than run-to-run noise. Report before → after, in the same units.
5. **Leave a check that fails on a regression.** Options: an allocation-free test for the hot path ([references/memory.md](references/memory.md)), a `size_of` assertion on hot structs, or the bench numbers in the commit body.

## Hot-path checklist

Read the code on the hot path against this table. The fix is usually to move the work out of the loop, not to make it faster inside it.

| Look for | Why it hurts | Instead |
|---|---|---|
| `Vec::push` past capacity, `format!`, `to_string`, `Box::new`, `collect()` per event | the allocator now and then takes a lock or makes a syscall, which shows up as tail spikes. Amortized growth is still a spike when it happens | size buffers at startup from known bounds, reuse them with `clear()`, use fixed capacity (`ArrayVec`, ring buffers) |
| `HashMap<String, _>` or symbol lookups per event | hashing, pointer chasing, cache misses | intern names once at startup, then index `Vec`s with dense `u32` ids |
| a `Mutex`/`RwLock` shared with another thread | contention parks the thread for microseconds | one owner per piece of state; pass data between threads over SPSC queues ([references/threads.md](references/threads.md)) |
| logging, `println!`, file or socket writes | syscalls, the stdout lock, formatting work | push a small `Copy` record into a ring buffer, then format and write it on another thread |
| a `dyn Trait` call inside an inner loop | indirect call, no inlining | generics or an enum. One `dyn` call per event at a boundary is fine |
| `Arc::clone` per event | an atomic read-modify-write on a shared cache line | pass `&T`; clone at setup |
| first touch of memory or of mmap'd pages | page faults: sub-µs to µs for minor faults, ms for major (disk) | prefault at startup ([references/memory.md](references/memory.md)) |
| two threads writing fields in one 64-byte line | false sharing: the line ping-pongs between cores | `crossbeam_utils::CachePadded` around each writer's data |
| `f64` running sums updated forever (rolling mean or variance) | add-then-subtract loses precision over millions of updates, so the result depends on the whole history | integer or fixed-point accumulators (exact), or a periodic re-sum of the window |
| `unwrap`, panics and indexing in tight loops | extra branches, and unwinding code that crowds the instruction cache | slices and iterators with one length check up front; `#[cold]` error paths |
| a tokio task on the latency-critical path | work stealing, wake-ups and moves between threads add jitter | a dedicated thread for the hot loop, with async I/O at the edges feeding it through a queue |

Not every row applies to every program. An offline backtest cares about throughput and determinism, so allocations and cache misses matter while pinning and OS tuning mostly don't. A live order path cares about every row.

## Data layout

- **Hot structs:** use `#[repr(C)]` with explicit fields, `Copy`, and no padding. Pin the size with `const _: () = assert!(size_of::<T>() == N);` so a new field shows up in review, not in the p99.
- **Keep touched fields together.** Keep the fields the loop reads in one struct. Move names, strings and metadata to a side table indexed by the same id.
- **AoS vs. SoA:**
  - Array of structs when the loop uses the whole record for each event.
  - Struct of arrays when it scans one field across many records (an indicator over closes, column stats). SoA is the layout the compiler can vectorize.
- **Numbers:** use fixed-point integers (for example `i64` in units of 1e-9) for prices and quantities when results must be exact and reproducible. `f64` is fine for derived analytics.
- **Time:** keep it as `i64` nanoseconds since the epoch, and convert to calendar dates only at the edges.

## Zero-copy time series

For series that are read in order, nothing beats an append-only file of fixed-size `Pod` records behind a small header, memory-mapped. Reading it is a `bytemuck::cast_slice`, with no parsing. Treat the file as input and check the header on open. The things that go wrong are alignment, a torn last record, endianness, writers working on a mapped file, and page faults on the first read. All of them are covered in [references/memory.md](references/memory.md).

## Threads

Start with one thread that owns the hot state. Add threads only for two reasons:
- **To move work off the hot path:** I/O, logging, persistence.
- **When one core is measurably saturated.** Then shard by key or instrument, so each thread owns its shard and shares nothing, with SPSC queues between them.

Pinning, spinning vs. parking, queue choice, false sharing, and async at the edges are in [references/threads.md](references/threads.md).

## Build

Check `[profile.release]`:
- `lto = "fat"` and `codegen-units = 1`.
- `panic = "abort"`, which means less unwinding code on hot paths. Tests and benches ignore it.
- `debug = "line-tables-only"`, so profiles show source lines at no runtime cost.

Use `-C target-cpu=native` only when the binary runs on the machine that built it. Otherwise pick a level such as `x86-64-v3`. Profile-guided optimization (`cargo pgo`) comes last, once the code is right.

## Reporting results

Say what was measured, how, and what changed:

```
<bench command>, release, 2 runs each, <machine>
before: <n> ms  (<x> M events/s)
after:  <n> ms  (<y> M events/s)
cause:  <what was removed from the hot path>
```

For latency, give p50, p99, p99.9, max and the sample count. A mean on its own hides the tail, and the tail is what low latency is about.
