---
name: julia-docstring-jump-style
description: 'Author or update Julia docstrings following the JuMP.jl docstring conventions. Use when writing, fixing, or normalizing docstrings for any Julia function, struct, constant, macro, or module. Covers the imperative one-line summary, indented signature, `## Arguments` / `## Keyword arguments` / `## Returns` / `## Example` / `## Notes` / `## See also` sections, jldoctest vs plain julia code fences, cross-references with [`name`](@ref), and the rules for public vs internal (underscore-prefixed) helpers.'
user-invocable: true
---

# Julia Docstring — JuMP Style

Reusable procedure for writing Julia docstrings that conform to the
[JuMP.jl docstring style](https://jump.dev/JuMP.jl/stable/developers/style/#Docstrings).
Applicable to any Julia package; not tied to a specific codebase.

## When to Use

- Adding a docstring to a newly written function, struct, macro, or constant.
- Rewriting an existing docstring to conform to the JuMP house style.
- Reviewing a PR that changes a public API and the docstring must match the new signature.
- Documenting an `_underscore` internal helper (use the abbreviated form below).

## Template — Public Function

```julia
"""
    function_name(arg1, arg2; kwarg1 = default, kwarg2 = default) -> ReturnType

One-line imperative summary ending in a period.

Optional longer description spanning one or two short paragraphs that explain
*what* the function does, not *how* it is implemented. Mention units, container
shape conventions, missing-value semantics, or other contracts when relevant.

## Arguments

 * `arg1::Type`: description of `arg1`.
 * `arg2::Type`: description of `arg2`.

## Keyword arguments

 * `kwarg1::Type = default`: description.
 * `kwarg2::Type = default`: description.

## Returns

Describe the structure and units of the return value.

## Example

```jldoctest
julia> function_name(1, 2)
3
```

## Notes

Caveats, edge cases, or version assumptions.

## See also

[`related_function`](@ref), [`AnotherFunction`](@ref).
"""
function function_name(arg1, arg2; kwarg1 = default, kwarg2 = default)
    ...
end
```

## Template — Internal Helper (underscore-prefixed)

Single line is enough. Skip all sections.

```julia
"""
    _helper(x, y) -> T

One-line description of what `_helper` returns.
"""
function _helper(x, y)
    ...
end
```

## Template — Struct

```julia
"""
    StructName

One-line summary.

# Fields

 * `field1::Type`: description.
 * `field2::Type`: description.
"""
struct StructName
    field1::Type
    field2::Type
end
```

## Template — Exported Constant

```julia
"""
    CONSTANT_NAME

One-line description including units and/or valid range.
"""
const CONSTANT_NAME = ...
```

## Template — Macro

```julia
"""
    @macro_name(args...)

One-line imperative summary.

## Example

```jldoctest
julia> @macro_name(x)
...
```
"""
macro macro_name(args...)
    ...
end
```

## House Rules (JuMP-derived)

1. **Signature line is indented 4 spaces** inside the docstring (not a fenced
   code block). Documenter.jl renders the indent as a Julia code block.
2. **Imperative mood, present tense** for the one-line summary: *"Compute …"*,
   *"Return …"*, *"Read …"* — not *"Computes"* or *"Returns"*.
3. **Section headers use `## ` (h2) with lowercase second word**:
   `## Keyword arguments`, not `## Keyword Arguments`. Standard sections:
   `## Arguments`, `## Keyword arguments`, `## Returns`, `## Example`,
   `## Notes`, `## See also`. Use `# Fields` (h1) for struct field lists.
4. **Bullet lists use ` * ` (space + asterisk + space)** with a leading space,
   not `-`. This matches JuMP exactly and renders consistently in Documenter.
5. **Cross-references** use `` [`function_name`](@ref) `` — backticked name
   inside the link text, `@ref` target.
6. **Examples**:
   - Prefer ```` ```jldoctest ```` when the example is deterministic, fast,
     and only depends on standard library or the documented package.
   - Use ```` ```julia ```` for anything that requires external fixtures or
     non-deterministic output.
7. **Units in argument descriptions**: always state units when ambiguous.
8. **Return arrow** `-> ReturnType` on the signature line is **required** for
   public functions, **optional** for internal helpers.
9. **Multi-method signatures**: list each signature on its own indented line
   at the top:
   ```
       f(x::Int)
       f(x::Float64; kw = 0.0)
   ```
10. **One docstring per method only when behavior differs.** Otherwise attach
    one docstring to the most general method.

## Procedure

1. **Read the function** end-to-end. Note: positional args, kwargs with
   defaults, return type, units, side effects (`!` suffix), error paths.
2. **Choose the template** (public function / internal helper / struct /
   constant / macro).
3. **Write the summary** in imperative mood, one sentence, < 80 chars.
4. **Fill `## Arguments` / `## Keyword arguments`** verbatim from the
   signature — do not invent kwargs.
5. **Document `## Returns`** including container type and meaning of keys /
   columns for collections.
6. **Add `## Example`** — `jldoctest` if feasible, otherwise plain `julia`.
7. **Add `## Notes`** for unit conventions, missing-data behaviour, mutation
   semantics, performance caveats.
8. **Cross-reference** every closely related function with `[`name`](@ref)`.
9. **Validate**: ensure the signature line matches the actual function
   definition (including default values), and that any `@ref` targets resolve.

## Anti-patterns

- Mixing `# Header` and `## Header` styles in the same docstring.
- Using `-` bullets instead of ` * ` (breaks visual diff against JuMP).
- Past tense or third-person summaries (*"Returns the …"*) — use imperative.
- Documenting `_internal` helpers as if they were public (sections, examples).
- Copying default values into the description text — they already appear in
  the signature line.
- `@ref` to functions that are not exported or not visible to Documenter.
- Fenced code block (```` ``` ````) around the signature instead of 4-space
  indent — breaks Documenter rendering.

## Worked Example

Before (non-conformant):
```julia
"""
Computes the sum of two numbers.
"""
function add(x, y) ...
```

After (JuMP-style):
```julia
"""
    add(x::Real, y::Real) -> Real

Compute the sum `x + y`.

## Arguments

 * `x::Real`: first addend.
 * `y::Real`: second addend.

## Returns

The sum as a `Real` of the promoted type.

## Example

```jldoctest
julia> add(2, 3)
5
```

## See also

[`Base.:+`](@ref).
"""
function add(x::Real, y::Real)
    return x + y
end
```
