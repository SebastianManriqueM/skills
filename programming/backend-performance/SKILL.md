---
name: backend-performance
description: "Measure and optimize backend performance in Python or Julia. Use when diagnosing slow batch jobs, services, CLIs, data pipelines, database access, or numerical workloads, or when reducing runtime, memory use, or allocations without changing results."
user-invocable: true
---

# Backend Performance

Use one workflow for both languages: the workload, comparison, and correctness
criteria are shared. Load only the relevant measurement skill:
[Python](../python-performance-measurement/SKILL.md) or
[Julia](../julia-performance-measurement/SKILL.md).

## 1. Define a workload and baseline

- Choose a representative input, including size and distribution. Add a larger
  or skewed case if it could expose different scaling. Record the fixture or
  seed and the exact invocation.
- Choose the primary metric and an acceptable trade-off before editing:
  wall time for a batch job, operations per second at fixed concurrency for
  a worker, tail latency for sustained traffic, or peak process memory for a
  memory-bound run. If reporting a percentile, include the sample count and
  load conditions; don't infer a meaningful p99 from a handful of timings.
- Measure the path users run, including file I/O, database work, serialization,
  or solver setup when those are part of the cost. Then measure the isolated
  operation if needed to explain the result. A faster kernel doesn't establish
  a faster job.
- Record the runtime, dependency environment, machine or job allocation,
  worker and thread counts, and relevant cache state. Run repeated samples and
  record a typical value and spread. Treat startup and steady-state as separate
  workloads; use fresh processes for startup and warm both variants for
  steady-state. Restore equivalent state between runs (files, database rows,
  mutable buffers, and caches) as appropriate.

## 2. Locate the bottleneck before choosing a fix

Profile a representative run separately from timed runs. Use phase timings,
query counts or plans, or worker metrics when the bottleneck is outside the
language runtime. Distinguish elapsed time from CPU time: time waiting on I/O,
locks, or a solver is still part of the job. Allocation volume and peak process
memory answer different questions; measure the latter at the process or job
level, including child processes when they are part of the workload.

| Observed cost | Try | Avoid |
| --- | --- | --- |
| Work grows too quickly with input size | Improve the algorithm or data structure; measure more than one size. | Micro-tuning an inner loop while repeated scans dominate. |
| Many small queries, reads, or writes | Batch calls, push filtering to the data source, or stream bounded chunks. Check query plans before adding indexes. | Per-row round trips, unbounded batch sizes, or indexes chosen without evidence. |
| Repeated work or conversions | Compute once and reuse within a clear lifetime. If caching across calls, define keys, invalidation, and memory limits. | Global caches with stale results or unbounded growth. |
| Allocation or memory pressure | Remove unnecessary copies and intermediates; preallocate or stream where the profile supports it. | Materializing a full Cartesian product or large temporary arrays just to avoid a loop. |
| Idle workers or contention | Find what workers wait on; try bounded concurrency and measure at the same offered load. | Adding workers blindly, oversubscribing solver or BLAS threads, or hiding failures with retries. |

## 3. Verify the result

- Change one main variable at a time. Repeat the same benchmark with comparable
  inputs, settings, and measurement policy. Do not compare a profiled run with
  an unprofiled one, a warm cache with a cold one, or unequal workloads.
- Run the affected tests and compare the public contract: values (with a
  justified tolerance for numerical work), units, schema, types, ordering,
  side effects, and errors as applicable. Do not save time by doing less
  required work.
- Report the command, workload, metric and units, repetitions and spread,
  before/after results, and any trade-offs. If the change is within run-to-run
  variation or a comparable baseline is missing, report it as inconclusive.
  Only add a benchmark gate when the workload and environment are stable enough
  to distinguish regressions from noise.
