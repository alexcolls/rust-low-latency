<div align="center">

# rust-low-latency

**An agent skill for low-latency Rust: allocation-free hot paths, cache-friendly layout, SPSC queues between pinned threads, zero-copy mmap time series, and tail-latency measurement.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Install](#install) ·
[When it triggers](#when-it-triggers) ·
[What it covers](#what-it-covers) ·
[Contents](#contents) ·
[License](#license)

</div>

Low latency means the per-event path does a small, bounded amount of work every time, and you can
prove it with a number. This skill teaches a coding agent to find that path, measure it, and take
the allocator, locks, syscalls, page faults and contended cache lines off it. The agent then reports
before and after in the same units.

It suits event loops, trading and market-data engines, backtest replay, order books, ring buffers
between threads, and memory-mapped time-series stores.

## Install

```sh
# This project only
npx skills add alexcolls/rust-low-latency

# Every project
npx skills add alexcolls/rust-low-latency -g
```

The [`skills` CLI](https://github.com/vercel-labs/skills) installs the skill for Claude Code and for
other agents that read `SKILL.md` skills. To install it by hand, copy this repository to
`.claude/skills/rust-low-latency/` in a project, or to `~/.claude/skills/rust-low-latency/` for all
projects.

## When it triggers

The agent loads the skill on its own when you ask for Rust code that's faster, lower-latency, less
jittery or higher-throughput. Mentioning events per second, p99, spikes, benchmarks, profiling,
flamegraphs, allocations in a loop, atomics shared between threads or core pinning also triggers it.
For example:

- "The backtest replays 10M bars in 3 seconds. Find where the time goes."
- "p99 on the order path jumps to 400 µs every few seconds. Why?"
- "Move logging off the market-data thread."
- "Read this mmap'd bar file without copying it."

In Claude Code you can also call it directly: `/rust-low-latency audit the hot path`.

## What it covers

| Area | What the agent does |
|---|---|
| Workflow | Names the hot path and its budget, takes a baseline with the project's own harness, profiles before it changes code, changes one thing at a time, and leaves a check that fails on a regression. |
| Hot-path checklist | Finds per-event allocations, symbol lookups, locks, logging, `dyn` calls in inner loops, `Arc::clone`, page faults, false sharing, drifting `f64` running sums, panics in tight loops, and tokio tasks on the critical path. Each comes with its fix. |
| Data layout | Uses `#[repr(C)]` hot structs with size assertions, chooses between arrays of structs and structs of arrays, and keeps prices in fixed point and time in `i64` nanoseconds. |
| Memory | Writes a counting-allocator test that proves the hot path doesn't allocate, prefaults memory, and reads `Pod` records from `memmap2` without copying. |
| Threads | Decides when a thread is worth adding, picks a queue (`rtrb`, `crossbeam`), chooses between spinning and parking, pins threads with `core_affinity`, pads shared data with `CachePadded`, and keeps async at the edges. |
| Measuring | Builds throughput and latency harnesses with `hdrhistogram`, corrects for coordinated omission, keeps runs comparable, and profiles with `perf`, flamegraphs and `dhat`. |
| Build | Sets the release profile (`lto`, `codegen-units`, `panic`, line tables), chooses a `target-cpu`, and leaves profile-guided optimization for last. |

`SKILL.md` is under 100 lines and is the only file the agent reads up front. The detail and code
live in `references/`, and the agent opens a reference only when the task needs it. The code
examples were compiled, and their tests run, against the December 2026 releases of `bytemuck`,
`memmap2`, `rtrb`, `hdrhistogram`, `core_affinity` and `crossbeam-utils`.

## Contents

```
rust-low-latency/
├── SKILL.md            Workflow, hot-path checklist, data layout, threads, build, reporting
└── references/
    ├── measuring.md    Harnesses, hdrhistogram, coordinated omission, perf, flamegraphs
    ├── memory.md       Allocation-free tests, page faults, zero-copy mmap records
    └── threads.md      Queues, spinning or parking, pinning, false sharing, atomics
```

## Pairs well with

[rust-skills](https://github.com/leonardomso/rust-skills) covers general Rust performance rules such
as `with_capacity`, inlining, LTO and atomic orderings. This skill points to its `perf-`, `opt-`,
`mem-` and `conc-` rules and covers only what is specific to latency.

## Contributing

Issues and pull requests are welcome. A change to the checklist should say what it costs on the hot
path and how to measure it, and every code example should compile.

## License

[MIT](LICENSE) © 2026 Alex Colls Outumuro
