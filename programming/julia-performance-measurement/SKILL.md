---
name: julia-performance-measurement
description: "Measure Julia backend workloads with profiling, allocation measurements, and benchmarks. Use when separating compilation from steady-state runtime or diagnosing slow Julia batch jobs, data pipelines, and numerical workloads."
user-invocable: true
---

# Measuring Julia performance

Use the [backend performance workflow](../backend-performance/SKILL.md) for
choosing a workload, comparing results, and verifying correctness.

| Question | Start with |
| --- | --- |
| How long does the workload take? | Run in the target project with the intended threads and solver settings. Separate fresh-process startup (including package loading and compilation when relevant) from warmed runs. |
| Where does Julia spend time? | Warm the workload, then use `Profile.@profile` and `Profile.print()` on a run long enough to collect useful samples. Clear prior samples with `Profile.clear()` when comparing profiles. |
| Does a hot function allocate or lose type information? | Use warmed `@timed` for elapsed time and allocated bytes. Use `@code_warntype` on the hot call to investigate inference, not as proof of a performance problem. Allocated bytes are not peak resident memory. |
| Is an isolated change faster? | Use `BenchmarkTools.@benchmark` if available in the benchmark environment. Interpolate external inputs with `$`, and read the median, spread, and allocation estimate. For mutation, set `evals=1` and reset the input in per-sample `setup` if setup is outside the measured work. |

For example, use Julia's standard library to capture each sample's elapsed
seconds and allocated bytes. Reset the input outside the timer and warm the
same call path before collecting steady-state samples:

```julia
using Statistics

function measure_sort(fixture)
    data = copy(fixture)
    result = @timed sort!(data)
    return (; seconds=result.time, bytes=result.bytes)
end

fixture = collect(50_000:-1:1)
measure_sort(fixture)
samples = [measure_sort(fixture) for _ in 1:7]
times = [sample.seconds for sample in samples]
println("Seconds: median=", median(times), ", range=", extrema(times))
println("Allocated bytes: ", extrema(sample.bytes for sample in samples))
```

With BenchmarkTools available, load it with `using BenchmarkTools` and try
`@benchmark sort!(data) setup=(data=copy($fixture)) evals=1` on the same fixture.

Keep hot code inside functions, pass values as arguments, and use concrete
element types for hot containers. Consider preallocation, in-place operations,
or fused broadcasting when allocation is the bottleneck. Use views when
avoiding a copy helps; a contiguous copy can be faster for repeated access.
Don't assume a broadcast is faster than a loop, don't hide a change in mutation
semantics, and don't use `@inbounds` to compensate for unverified indexing.

See Julia's [performance tips](https://docs.julialang.org/en/v1/manual/performance-tips/),
[profiling manual](https://docs.julialang.org/en/v1/manual/profile/), and the
[BenchmarkTools manual](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/).
