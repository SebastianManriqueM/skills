---
name: python-performance-measurement
description: "Measure Python backend workloads with wall-clock timing, CPU profiling, and allocation tracing. Use when benchmarking Python code or investigating runtime and memory costs in batch jobs, services, and data pipelines."
user-invocable: true
---

# Measuring Python performance

Use the [backend performance workflow](../backend-performance/SKILL.md) for
choosing a workload, comparing results, and verifying correctness.

| Question | Start with |
| --- | --- |
| Which stage makes the job slow? | Time meaningful phases and the full path with `time.perf_counter()`, a monotonic wall-clock timer. Include result consumption for lazy or streaming code. |
| Where does Python spend its time? | Use `cProfile` on a representative run and inspect cumulative time with `pstats`. Profile separately from the benchmark; instrument the database, external solver, or native code separately when it dominates. |
| Is an isolated change faster? | Use `timeit.repeat()` for a small, repeatable operation. Divide each result by `number` for seconds per call. `timeit` disables cyclic garbage collection by default; enable it explicitly when collection is part of the workload, or time the full job instead. |
| What drives memory use? | Use `tracemalloc` for traced Python allocation peaks and snapshot differences. It isn't a substitute for process or job peak memory, especially with native libraries and subprocesses. |

For whole operations, prepare fresh equivalent inputs outside the timer unless
input preparation is itself part of the path being measured. For example, this
measures sorting the same input on each run without timing the copy:

```python
from statistics import median
from time import perf_counter

fixture = list(range(50_000, 0, -1))
samples = []
for _ in range(7):
    data = fixture.copy()
    start = perf_counter()
    data.sort()
    samples.append(perf_counter() - start)

print(f"seconds: median={median(samples):.6f}, range={min(samples):.6f}..{max(samples):.6f}")
```

For a measured NumPy or pandas bottleneck, try one-pass extraction into arrays,
reuse arrays for filtering and totals, and build a DataFrame once from column
arrays instead of building rows one at a time. Prefer broadcasting or chunking
when it avoids large `repeat` or `tile` intermediates. Don't replace a clear
loop with vectorization that increases memory pressure, changes missing-value
behavior, or reorders rows. Compare values, dtypes, index, and column order.

See Python's [`time`](https://docs.python.org/3/library/time.html),
[`timeit`](https://docs.python.org/3/library/timeit.html),
[`profile`](https://docs.python.org/3/library/profile.html), and
[`tracemalloc`](https://docs.python.org/3/library/tracemalloc.html) references.
