---
name: benchmark-checklist
description: Vet a performance or benchmark measurement (limiter, tuning, limits, errors, repeatability, relevance, and whether the work happened) before reporting or acting on it. Use when running a benchmark or claiming a speedup or regression.
disable-model-invocation: true
---

# Benchmark Checklist

Use this when producing a performance number: a before/after diff, a regression claim, an optimization loop, or a library or config choice. Answer each question with evidence from a run, not a guess from reading code.

For a quick ballpark the user asked for, one run is enough. Still check questions 4 and 7, and say that it is one run. Skip the rest unless that run looks wrong. A choice between options is never a ballpark.

## Before running anything

- Write down the exact claim you expect to make ("export is 30% faster at p50 on the 60k-row dataset"). The questions below test that sentence.
- Read the measurement script. Note what it times, counts, and ignores.
- Check machine load (`uptime`, `nproc`). If the machine is busy and you cannot quiet it, interleave both sides so they see the same noise, and state that in the report.

## The 7 checks

1. **Why not double?** Name the limiter. Profile in a separate run you do not report (profilers slow the code down) using CPU/process stats, a runtime profiler (`node --cpu-prof`, `py-spy`, `perf`), I/O wait, or syscall counts, and map the hot spot to source. Check the load generator too: if it saturates first, you measured the load generator.
2. **Was it tuned?** Run every side the way production runs it: release builds, production flags/env, batching, connection pools, realistic cache state, and matching versions/data. If one side runs on untuned defaults, you compared configs, not implementations.
3. **Did it break limits?** Check the arithmetic against disk/network bandwidth, core counts, and Amdahl's law. Removing a step that takes 10% of the run can make the run at most ~11% faster. A result past a physical limit measured a cache, no-op, or bug.
4. **Did it error?** Count failures and non-success responses, and verify outputs are correct, not just present. Fast rejections look like speedups.
5. **Does it reproduce?** Run each side at least 5 times, alternating (A, B, A, B) so warmup, caches, and drift favor neither. Report median and range. A gap smaller than run-to-run spread is no measurable difference.
6. **Does it matter?** Pair any microbenchmark with the end-to-end path a user waits on, using realistic data sizes and concurrency, and state the micro result's share of the whole.
7. **Did it even happen?** Confirm the work actually executed inside the timed region: requests reached the server, rows were written, bytes were read, and results were consumed. Lazy iterators, unawaited promises, JIT dead-code elimination, and timeouts produce vacuously true timings.

## Performance mantras (try in order, cheapest first)

1. Don't do it. Stop work whose result nothing uses rather than cheapening it.
2. Do it, but don't do it again.
3. Do it less.
4. Do it later.
5. Do it when they're not looking.
6. Do it concurrently.
7. Do it cheaper.

## Report

- Lead with the verdict: faster, slower, no measurable difference, or inconclusive.
- Give the number with its unit, run count, range, and limiter (for example: "p50 41 ms to 33 ms, median of 7 interleaved runs per side, range 32 to 35 ms after, bound by JSON parsing on one core").
- Call the verdict inconclusive if you cannot name the limiter, a side ran untuned, or you could not verify checks 4 and 7.
