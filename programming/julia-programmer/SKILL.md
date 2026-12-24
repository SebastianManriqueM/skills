---
name: julia-programmer
description: "Idiomatic Julia coding standards for production-grade modules. Use when writing, reviewing, or refactoring any Julia source file: function signatures (max 2 positional args, rest keyword), `!`-suffix mutation convention, single-responsibility helpers, multiple dispatch over flags, type stability, broadcasting, DataFrames patterns, and the test-driven-development loop (red → green → refactor) with `Test.jl` and `@testset`. Pairs with `julia-docstring-jump-style` for documentation and with `powersystems-jl` / `powersimulations-jl` for domain APIs."
user-invocable: true
---

# Julia Programmer — House Coding Standards

Authoritative coding standards for Julia source files in this repository.
Applies to all `*.jl` files under `analysis_tools/`, `pcm_sim/`, and any
new module. Pairs with the [`julia-docstring-jump-style`](../julia-docstring-jump-style/SKILL.md)
skill (docstrings) and with [`powersystems-jl`](../powersystems-jl/SKILL.md)
/ [`powersimulations-jl`](../powersimulations-jl/SKILL.md) (domain APIs).

## When to Use

Load when the task involves any of:

- Writing a new function, struct, or module.
- Refactoring an existing function (splitting, renaming, retyping).
- Reviewing a PR for style or maintainability.
- Setting up a `Test.jl` suite or adding a new `@testset`.
- Deciding between positional vs keyword arguments, or mutating vs pure.

For unexpected failures, start with the
[debugging workflow](../debugging-workflow/SKILL.md) before editing production
code, then use this skill to implement and verify the fix.

## Core Principles

1. **Test-Driven Development (TDD)** — write a failing `@testset` first,
   make it pass with the smallest change, then refactor. No production
   code without a corresponding test.
2. **Single Responsibility Principle (SRP)** — one function does one
   logical thing. If the docstring needs the word "and" to describe what
   it returns, split it.
3. **Stable public surface** — exported names and their signatures are a
   contract; breaking them requires a deprecation cycle, not a silent
   rename.
4. **Multiple dispatch over flags** — prefer dispatching on a type to
   branching on a `Symbol` or `Bool`.
5. **Type stability** — return the same concrete type on every code path
   inside a function.
6. **Pure by default, mutating when explicit** — the `!` suffix is the
   only signal that a function mutates an argument.

## Function Signature Rules

### Positional vs keyword arguments

- **At most 2 positional (mandatory) arguments.** Everything else is a
  keyword argument with a default.
- **The first positional argument is the one the function acts on**
  (the subject). Mutating functions must place the mutated object first.
- Keyword arguments are passed after a `;` and always have defaults
  unless the function genuinely cannot work without an explicit value.

```julia
# Good — subject first, two positional max, options are kwargs.
function compute_pre_contingency_limits(
    sys::PSY.System,
    n1_df::DataFrame;
    rating_type::Symbol = :lte,
    rating_fallback::Symbol = :cont,
    skip_zero_lodf::Bool = true,
)
    # ...
end

# Bad — too many positional args, no clear subject.
function compute_pre_contingency_limits(sys, n1_df, base_df, mapping, ratings,
                                         rating_type, skip_zero_lodf)
end
```

### Mutation convention — the `!` suffix

A trailing `!` is **mandatory** when the function mutates any of its
arguments. The mutated argument is always the first positional argument.

```julia
# Pure — no mutation, no bang.
build_psse_to_psy_mapping(rts_data_dir) -> Dict

# Mutating — bang, mutated object first.
add_n1_interfaces!(sys, contingency_paths; kwargs...) -> Vector{TransmissionInterface}
```

Internal helpers that mutate dictionaries / accumulators follow the same
rule even when not exported.

### Type annotations

- Annotate **public** function arguments with concrete or abstract types
  that document the contract (`sys::PSY.System`, `df::DataFrame`,
  `ratings::AbstractDict`).
- Use abstract supertypes (`AbstractString`, `AbstractVector`) for inputs
  that should accept any conforming concrete type.
- Annotate the return type via `->` in the signature and via the
  docstring's indented signature line.
- Use type **parameters** (`T <: PSY.Branch`) when a helper must dispatch
  on the element type of a collection.

### Naming

- `snake_case` for functions, variables, and module-level constants that
  are not type-like (e.g. `default_bin_colors`).
- `UPPER_SNAKE_CASE` for exported constants and configuration tables
  (e.g. `DEFAULT_VOLTAGE_BINS`, `DOUBLE_CIRCUIT_SUFFIX`).
- `CamelCase` for types, structs, and modules.
- Underscore-prefix (`_helper`) for private helpers not in `export`.

## Single Responsibility Principle

A function should be describable in one imperative sentence ending in a
period. If you need "and", split.

Decompose responsibilities along these axes:

| Axis | Example pair |
|------|--------------|
| **IO vs computation** | `read_psse_n1_lines` (IO) ↔ `compute_pre_contingency_limits` (pure) |
| **Per-element vs aggregation** | `_pre_contingency_limit_per_pair` ↔ `_aggregate_over_monitored` |
| **Build vs attach** | `_build_n1_interface` (returns object) ↔ `add_n1_interfaces!` (mutates `sys`) |
| **Validate vs use** | `_check_branch_uid` ↔ caller assumes valid |

The orchestrator (the public `!` function) should be a thin sequence of
calls into single-responsibility helpers — not a multi-screen procedure.

## Multiple Dispatch Over Flags

Prefer dispatching on a type to branching on a `Symbol`/`Bool` when the
branches have different return shapes or call different downstream code.

```julia
# Prefer
get_branch_rating(branch::PSY.ACBranch, ::Val{:cont}) = PSY.get_rating(branch)
get_branch_rating(branch::PSY.ACBranch, ::Val{:lte})  = PSY.get_rating_lte(branch)

get_branch_rating(branch, kind::Symbol) = get_branch_rating(branch, Val(kind))

# Over
function get_branch_rating(branch, kind::Symbol)
    if kind == :cont
        return PSY.get_rating(branch)
    elseif kind == :lte
        return PSY.get_rating_lte(branch)
    else
        error("unknown rating kind $kind")
    end
end
```

For boolean toggles like `verbose::Bool = true` or
`skip_zero_lodf::Bool = true`, a keyword argument is appropriate — these
are options, not domain dimensions.

## Version-Sensitive Dependency APIs

Check the active Julia project and the resolved version in `Manifest.toml` or
with `Base.pkgversion` on the loaded dependency. Verify the signature and
behavior against that version's official docs or installed methods. Run a
minimal call in the active project when accepted arguments or the return shape
matter. Report what you could not verify and do not assume the latest docs apply.

## Type Stability and Performance

Use [backend performance](../backend-performance/SKILL.md) to profile and
benchmark before optimizing. [Julia performance measurement](../julia-performance-measurement/SKILL.md)
covers compilation warm-up, allocation measurement, and mutation-safe
benchmarks.

- Return the same concrete type on every code path of a function. Do not
  return `nothing` from one branch and a `DataFrame` from another.
- Avoid abstract container element types (`Vector{Any}`) — use a concrete
  element type or a `Union{Nothing, T}` when truly optional.
- Pre-allocate when the size is known. Use `sizehint!` for dictionaries
  with predictable growth.
- Use broadcasting (`f.(x)`) when it makes elementwise operations clearer.
  Do not assume it is faster than an explicit loop.
- Reach for `view(...)` and `@views` only when profiling shows allocations
  matter — readability comes first.

## DataFrames Conventions

- Wide-format DataFrames have a `DateTime` first column; subsequent
  columns are component names (`String`). Do not rename or reorder these
  columns silently.
- Missing values for `Float64` columns are encoded as `NaN`, not
  `missing`. Guard statistics with `!isnan(v)` rather than `skipmissing`.
- Use `select`, `transform`, and `combine` with the `Source => Function =>
  :target` syntax over manual broadcasting on columns.

## Error Handling

- Validate **at system boundaries only** (public API entry points, file
  IO, CSV parsing). Do not duplicate the same `@assert` in every internal
  helper.
- Use `throw(ArgumentError("message"))` for caller errors;
  `throw(DomainError(x, "message"))` for invalid numeric inputs.
- Use `@info`, `@warn`, `@error` (not `println`) for diagnostics. Reserve
  `@warn` for situations the user should know about; `@info` for normal
  progress.

## Test-Driven Development Loop

Follow **red → green → refactor**:

1. **Red** — write a `@testset` describing the desired behaviour. It must
   fail (because the function does not yet exist, or the bug is present).
2. **Green** — implement the minimum code to make the test pass.
3. **Refactor** — improve names, split functions, remove duplication.
   Tests must stay green.

For changes spanning contracts or layers, use
[multi-module changes](../multi-module-changes/SKILL.md) to plan and verify
working slices through the public interface. Small changes do not need a
separate slicing plan.

### Test file structure

```julia
using Test
using DataFrames
include(joinpath(@__DIR__, "..", "my_module.jl"))

@testset "my_module.jl" begin
    @testset "compute_xyz" begin
        @testset "happy path" begin
            df = DataFrame(DateTime = [DateTime("2020-01-01T00")], A = [1.0])
            result = compute_xyz(df)
            @test result ≈ 1.0 atol = 1e-9
        end

        @testset "NaN inputs are skipped" begin
            df = DataFrame(DateTime = [DateTime("2020-01-01T00")], A = [NaN])
            @test isnan(compute_xyz(df))
        end

        @testset "argument validation" begin
            @test_throws ArgumentError compute_xyz(DataFrame())
        end
    end
end
```

### Test patterns

- **One @testset per function**, nested by scenario (happy path, edge
  case, error). The top-level `@testset` name matches the source file.
- **Synthetic fixtures** for pure helpers (small in-memory DataFrames).
  Use real fixtures (PSI results, PSY systems) only for integration tests.
- **Assertions**:
  - `@test x == y` for exact equality (Ints, Strings, Bools).
  - `@test x ≈ y atol = 1e-9` for floats; never `==` on `Float64`.
  - `@test isnan(x)` — not `x == NaN` (always false).
  - `@test_throws ArgumentError f(...)` for boundary validation.
  - `@test_logs (:warn, r"pattern") f(...)` when verifying diagnostics.
- **Idempotence tests** for `!` functions: call twice, assert the second
  call is a no-op or produces the same final state.

## Docstrings

Every exported function, struct, module, and public constant has a
docstring. Follow the [`julia-docstring-jump-style`](../julia-docstring-jump-style/SKILL.md)
skill for the full format. Key rules:

- Indented 4-space signature line at the top, with `-> ReturnType`.
- Imperative one-line summary.
- Section headers `## Arguments`, `## Keyword arguments`, `## Returns`,
  `## Example`, `## Notes`, `## See also`.
- Cross-references via `` [`name`](@ref) ``.
- Underscore-prefixed helpers get a one-line docstring only.

## Module Structure

Each module file should follow this order:

```julia
module MyModule

# 1. Imports (stdlib first, then external, then internal aliases).
using DataFrames
using PowerSystems
const PSY = PowerSystems

# 2. Constants (UPPER_SNAKE_CASE, exported if part of the API).
const DEFAULT_TOLERANCE = 1e-6
export DEFAULT_TOLERANCE

# 3. Includes for source split across files.
include("io.jl")
include("compute.jl")
include("build.jl")

# 4. Exports — public surface only.
export add_things!,
       compute_thing,
       read_thing

end # module
```

Never put `using` statements inside functions. Never `include` inside a
function. The data layer (IO) and the compute layer must live in separate
files when the module exceeds ~200 lines.

## Anti-patterns

- **Long positional argument lists**. If you have 5 positional arguments,
  4 of them should be keyword arguments with defaults.
- **Mutation without `!`**. Silent mutation through a non-bang function
  is the single most common source of regressions.
- **Validating in every helper**. Validate at the boundary; trust the
  internal caller.
- **`if kind == :a elseif kind == :b else error(...)`** chains. Dispatch
  on `Val(kind)` instead.
- **Returning `nothing` on the error path and a `DataFrame` on success**.
  Type-unstable; pick one return type or throw.
- **`@test result == 0.3`** on `Float64`. Use `≈` with an explicit `atol`.
- **`println` debugging left in source**. Use `@info` / `@debug` and
  remove before commit.
- **Tests that depend on the order of other tests**. Each `@testset` must
  be independent and reorder-safe.
