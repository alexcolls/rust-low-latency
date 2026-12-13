# Measuring

## Throughput or latency

- **Throughput** (events/s) is the right metric for offline work: replays, backtests, batch transforms. Time the whole run and divide.
- **Latency** is a distribution: the time from an input arriving to its output. Record every event's latency into a histogram and report quantiles. A mean hides exactly the spikes this work is about.

## Throughput harness

Build the inputs outside the timed region, warm up once, then time a few runs and keep the best and the median:

```rust
use std::hint::black_box;
use std::time::Instant;

let inputs = make_inputs(); // not timed
run(black_box(&inputs)); // warm-up: page faults, caches, lazy init
let mut runs: Vec<f64> = (0..5)
    .map(|_| {
        let start = Instant::now();
        black_box(run(black_box(&inputs)));
        start.elapsed().as_secs_f64()
    })
    .collect();
runs.sort_by(f64::total_cmp);
let rate = |s: f64| inputs.len() as f64 / s / 1e6;
println!("best {:.1} M/s, median {:.1} M/s", rate(runs[0]), rate(runs[2]));
```

Return something from `run` (a checksum or a count) and pass it through `black_box`, or the optimizer may delete the work.

For one function such as an indicator update, criterion gives statistics and comparisons between runs. For end-to-end numbers, use the project's own harness so results stay comparable over time.

## Latency harness

Use [`hdrhistogram`](https://docs.rs/hdrhistogram). It allocates when it's created and never while recording:

```rust
use hdrhistogram::Histogram;
use std::time::Instant;

// 1 ns to 10 s, 3 significant digits.
let mut hist = Histogram::<u64>::new_with_bounds(1, 10_000_000_000, 3).unwrap();
for event in warmup {
    handle(event);
}
for event in events {
    let start = Instant::now();
    handle(std::hint::black_box(event));
    hist.saturating_record(start.elapsed().as_nanos() as u64);
}
for (label, q) in [("p50", 0.5), ("p99", 0.99), ("p99.9", 0.999)] {
    println!("{label}: {} ns", hist.value_at_quantile(q));
}
println!("max: {} ns, n = {}", hist.max(), hist.len());
```

- **Timer cost.** `Instant::now()` costs tens of nanoseconds on Linux. That's noise for work above roughly 1 µs. For handlers that take under about 200 ns, time batches of events instead, or read the TSC through `quanta`.
- **Sample count.** p99.9 needs well over 1,000 samples to mean anything. Aim for 100k or more, and report n.
- **Warm-up.** Run some events before recording. The first ones pay for page faults and cold caches. That cost is real, but it's a startup number, not a steady-state one.

## Coordinated omission

Suppose a harness sends the next input only after the previous one returns (a closed loop), or replays a feed as fast as it can. Then a 5 ms stall is recorded as a single slow sample, and the inputs that would have queued behind it are never measured. The p99 looks great, and it's wrong.

- **Open loop:** schedule inputs at their intended arrival times, and measure each latency from the intended time, not from when the input was actually sent.
- **When you can't schedule:** `hist.record_correct(value, expected_interval)` back-fills the samples a stall swallowed.
- **Offline replays and backtests:** inputs have no arrival times, so this doesn't apply. Report throughput.

## Keeping runs comparable

- Use a release build, the same machine, and the same command every time.
- Close heavy apps and stay on AC power. Use the `performance` governor if you can change it.
- Pin the benchmark: `taskset -c 3 <cmd>`. This removes scheduler migration noise.
- Run at least twice. Differences under about 3–5% are noise unless repeated runs agree.
- `hyperfine '<cmd>'` times whole commands, with warm-up and statistics.

## Profiling

```sh
# Shape of the run: IPC, cache and branch misses, page faults.
perf stat -e task-clock,cycles,instructions,branch-misses,cache-misses,page-faults,major-faults -- ./target/release/app ARGS

# Where time goes. Set debug = "line-tables-only" in the release profile for readable stacks.
perf record -g --call-graph dwarf -- ./target/release/app ARGS && perf report
cargo flamegraph -- ARGS            # cargo install flamegraph; builds release by default

# False sharing: look for cache lines with high HITM counts.
perf c2c record -- ./target/release/app ARGS && perf c2c report

# Allocations: how many, and from where.
heaptrack ./target/release/app ARGS
```

How to read `perf stat`:
- IPC below about 1 on a compute loop usually means memory stalls, so look at layout and cache misses.
- Page faults that keep growing with run length mean memory is first touched mid-run.
- Major faults mean disk reads.

If `perf` refuses to run, `kernel.perf_event_paranoid` is too strict. Lowering it is the user's call, so ask before changing system settings.
