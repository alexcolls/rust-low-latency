# Threads, queues, pinning

## When to add a thread

Start with one thread owning the hot state. That gives no locks, no cache-line traffic and deterministic order. Add threads for two reasons only:

1. **Get work off the hot path.** Network and disk I/O, logging, persistence and metrics export run elsewhere, connected to the hot thread by queues.
2. **One core is measurably saturated.** Shard by key (instrument, account, connection) so each thread owns its shard outright: shared-nothing, thread per core. Don't share one structure behind a lock.

## Picking a queue

| Shape | Use | Notes |
|---|---|---|
| 1 producer → 1 consumer | [`rtrb`](https://docs.rs/rtrb) | bounded and wait-free, with no allocation after creation; the default for hot handoffs |
| 1 → 1, needs blocking or `select!` | `crossbeam_channel::bounded` | parking costs microseconds per wake-up |
| many → 1 | one `rtrb` per producer, polled in turn | no shared tail to contend on; or `crossbeam_channel::bounded` if latency is less critical |
| many ↔ many, fixed capacity | `crossbeam_queue::ArrayQueue` | bounded MPMC |

Avoid unbounded channels on hot paths. They allocate as they grow and hide backpressure until memory runs out. `std::sync::mpsc` is fine off the hot path.

```rust
let (mut tx, mut rx) = rtrb::RingBuffer::<Event>::new(1 << 16); // allocated once

// Producer (I/O thread)
if let Err(rtrb::PushError::Full(_event)) = tx.push(event) {
    dropped.fetch_add(1, Ordering::Relaxed); // the full policy, made visible
}

// Consumer (hot thread)
loop {
    match rx.pop() {
        Ok(event) => engine.on_event(event),
        Err(_) => std::hint::spin_loop(),
    }
}
```

Decide what happens when the queue is full, and count every time it happens:
- **Drop and count:** for snapshots that are replaced anyway.
- **Conflate:** keep only the latest value per key.
- **Block the producer:** for anything that must not be lost, such as orders and persistence.

## Spinning or parking

- **Spinning** (`std::hint::spin_loop()` in a polling loop) wakes in about 100 ns, but it burns a whole core at 100%. Use it on dedicated, isolated cores of live machines.
- **Parking** (blocking `recv`, a condvar, `thread::park`) costs microseconds per wake-up. Use it everywhere else.
- **Hybrid:** spin a bounded number of times, then `yield_now()`, then park. A good default when the machine is shared.

Don't spin on laptops or in CI. It slows everything else down and makes the measurements lie.

## Pinning

```rust
let cores = core_affinity::get_core_ids().expect("core ids");
std::thread::spawn(move || {
    core_affinity::set_for_current(cores[3]); // first thing in the thread
    hot_loop();
});
```

- Avoid core 0, which usually handles interrupts. Avoid hyperthread siblings of other hot threads; `lscpu -e` shows which logical CPUs share a `CORE`.
- Machine-level isolation is deployment config, not code. Document it next to the binary rather than calling it from the program:
  - `isolcpus=` and `nohz_full=` kernel parameters.
  - IRQ affinity.
  - `cpupower frequency-set -g performance`.
- For a quick check without changing code, use `taskset -c 3 <cmd>`.

## False sharing

When two threads write different variables in the same cache line, the line bounces between cores, and each write costs a cross-core transfer:

```rust
use crossbeam_utils::CachePadded;
use std::sync::atomic::AtomicU64;

struct Counters {
    produced: CachePadded<AtomicU64>, // written by the producer only
    consumed: CachePadded<AtomicU64>, // written by the consumer only
}
```

`CachePadded` pads to 128 bytes on x86_64 and aarch64, because the adjacent-line prefetcher pulls lines in pairs. Find false sharing with `perf c2c` (high HITM on a line written by several threads). Per-thread stats that are merged when read avoid shared counters entirely.

## Atomics

- One writer publishing data to readers: the writer stores with `Release` after writing the data, and readers load with `Acquire` before reading it.
- Counters read only for stats: `Relaxed`.
- Test anything lock-free you write with `loom`. Better still, don't write it: `rtrb` and `crossbeam` already cover the common shapes and are tested.

## Async at the edges

Run tokio on its own threads, not pinned to the hot cores, for sockets and HTTP. Its work-stealing scheduler is good for throughput but adds jitter, so keep it out of the latency-critical loop:
- Hand decoded events to the hot thread over an SPSC queue.
- Send results back over another queue.
- Never `.await` on the hot thread.
- For a per-connection thread where latency matters, a `current_thread` runtime avoids moves between threads.
