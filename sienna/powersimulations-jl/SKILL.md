---
name: powersimulations-jl
description: 'Read saved PowerSimulations.jl (PSI) simulation results in Julia. Use for SimulationResults, SimulationProblemResults, get_decision_problem_results, get_emulation_problem_results, list_*_names, read_realized_*, TableFormat.LONG/WIDE, and formulation-specific keys such as PTDFBranchFlow__Line, FlowActivePowerVariable__Line, FlowActivePowerToFromVariable__Line, VoltageMagnitude__ACBus, and ActivePowerVariable__ThermalStandard. Includes rolling UC/ED, reduced branch flows, and flowgate/SCUC result interpretation. Verified against PSI v0.38.5; check the project pin for older runs.'
user-invocable: true
---

# PowerSimulations.jl Result-Reading Quick Reference

## When to use

Use this reference when opening a saved run, selecting a decision or emulation
problem, or debugging missing keys, mismatched time series, and reduced-network
flows. For building templates, configuring solvers, or executing simulations,
see the [official documentation](https://sienna-platform.github.io/PowerSimulations.jl/stable/).

## Check the version and open the results

Check `Manifest.toml` or `Base.pkgversion(PSI)` in the active Julia project.
Prefer the producer's environment when opening an existing run. Do not upgrade
project pins or assume a saved store is portable across PSI versions just to
read results.

```julia
import PowerSimulations as PSI

results = PSI.SimulationResults(output_root, simulation_name)
PSI.list_decision_problems(results)
uc = PSI.get_decision_problem_results(results, "UC")
```

- `output_root` is the parent of the simulation execution directories. The
  named constructor selects the latest execution by default; pass an integer
  third argument to select one explicitly. The path-only constructor can infer
  the name when the output root has a single simulation name, or open a
  specific execution directory containing `data_store`.
- For a finished in-memory `Simulation`, use `PSI.SimulationResults(sim)`.
  Decision problem names match those used by the run, not necessarily `"UC"`
  or `"ED"`. Use `PSI.get_emulation_problem_results(results)` for emulation
  output and check that it contains the expected keys.
- Keep the default status check. `ignore_status = true` is for diagnosis only;
  results from an unsuccessful simulation may be incomplete or invalid.

## Discover keys before choosing a reader

In v0.38.5, the `list_*_names` methods return encoded strings. Match the exact
key against the corresponding list, then use the reader for that result kind.

| Result kind | Discover | Read a realized series |
|---|---|---|
| Variable | `PSI.list_variable_names(r)` | `PSI.read_realized_variable(r, key)` |
| Parameter | `PSI.list_parameter_names(r)` | `PSI.read_realized_parameter(r, key)` |
| Auxiliary variable | `PSI.list_aux_variable_names(r)` | `PSI.read_realized_aux_variable(r, key)` |
| Expression | `PSI.list_expression_names(r)` | `PSI.read_realized_expression(r, key)` |
| Constraint dual | `PSI.list_dual_names(r)` | `PSI.read_realized_dual(r, key)` |

Typical keys are `<ResultType>__<ComponentType>`, optionally with additional
metadata (for example, `ActivePowerReserveVariable__VariableReserve__ReserveUp__Spin_Up_R1`).
Use the stored key rather than guessing its suffix from an abstract type or
component name. Start with the network formulation for flows and voltages,
the device formulation for dispatch and commitment, and the service
formulation for reserves. Then confirm against the stored result lists.

### Common keys to look for

| Quantity | Example key | What to check |
|---|---|---|
| Thermal dispatch | `ActivePowerVariable__ThermalStandard` | A compact formulation may store `PowerAboveMinimumVariable__ThermalStandard` instead; it is not total output. |
| Thermal commitment | `OnVariable__ThermalStandard`, `StartVariable__ThermalStandard`, `StopVariable__ThermalStandard` | Only look for the decisions created by the selected UC formulation, not in dispatch-only results. |
| Renewable dispatch and availability | `ActivePowerVariable__RenewableDispatch`, `ActivePowerTimeSeriesParameter__RenewableDispatch` | The former is a decision, the latter an input; fixed-output units need not have a dispatch variable. |
| Static load | `ActivePowerTimeSeriesParameter__PowerLoad` | Look under parameters, not dispatch variables. |
| Balance slacks | `SystemBalanceSlackUp__System`, `SystemBalanceSlackDown__Area` | If enabled, suffix depends on the network model; full AC can distinguish `__ACBus__P` and `__ACBus__Q`. |
| Area balance dual | `CopperPlateBalanceConstraint__Area` | A model constraint does not guarantee a recorded dual; check the dual list. |

### Defensive read pattern

Check the matching `list_*_names` before reading. For a required result, fail
with the problem name, missing key, and result kind. For an optional result,
record that it was not available and continue only if downstream logic can
handle that case. Do not convert an absent key, column, or dual into zero.

## Realized intervals, lookahead, and table shape

For rolling decision models, `read_realized_*` stitches the implemented
interval from each solve and excludes overlapping lookahead. Use
`read_variable`, `read_expression`, or the corresponding per-window reader
when you need the full forecast horizon keyed by solve start timestamp.
For example, with a 48-hour horizon and 24-hour interval at hourly resolution,
each complete solve contributes 24 realized timestamps, not 48.
For a realized slice, use `start_time` and `len` (number of result time steps,
not number of long-format rows). Per-window decision reads instead use
`initial_time` and `count`.

- `PSI.TableFormat.LONG` is the default in v0.38.5. Component-by-time results
  normally have `DateTime`, `name`, and `value`; a result with two non-time axes
  can also have `name2`. Inspect the axis meanings before grouping or joining.
- Pass `table_format = PSI.TableFormat.WIDE` explicitly when downstream code
  expects `DateTime` first, followed by columns named for each component. This
  format does not support results with two non-time axes. Check the timestamp
  grid and component columns before comparing cases. For wide output, check
  `df.DateTime` against the expected calendar; for long output, compare the
  timestamps per result series rather than treating repeated timestamps across
  components as duplicates.
- Reads of result types flagged for natural-unit conversion already scale by
  model base power. In v0.38.5 this includes `PTDFBranchFlow` and the usual
  active branch-flow variables (MW); do not multiply them by base MVA again.
  Check other result types independently rather than assuming every value is
  in MW.

Batch selected keys of the same kind rather than repeatedly opening the
disk-backed HDF5 store. Plural realized readers return dictionaries keyed by
encoded string; omitting the key list requests all keys of that kind.

```julia
dispatch_key = "ActivePowerVariable__ThermalStandard"
dispatch_key in PSI.list_variable_names(uc) ||
    error("UC: required variable $dispatch_key is not stored")
dispatch = PSI.read_realized_variables(
    uc, [dispatch_key]; table_format = PSI.TableFormat.WIDE,
)[dispatch_key]
```

In-memory stores and preloaded decision results can avoid disk reads. For
repeated reads of the same decision-model windows, see `PSI.load_results!`
(`count` windows, optional `initial_time`, and selected keys by result kind).

## Branch flows by formulation

These are examples for **AC transmission branches**. Replace `Line` with the
actual stored type (e.g. `MonitoredLine`, `Transformer2W`, `TapTransformer`);
check the result lists, especially for custom branch models and HVDC.

| Network or result source | Typical stored key | Result kind |
|---|---|---|
| `PTDFPowerModel` / `AreaPTDFPowerModel`, standard AC branch | `PTDFBranchFlow__Line` | Expression; signed from-bus to to-bus |
| `DCPPowerModel` | `FlowActivePowerVariable__Line`, `VoltageAngle__ACBus` | Variables; signed flow and bus angle |
| Full AC (e.g. `ACPPowerModel`) | `FlowActivePowerFromToVariable__Line`, `FlowActivePowerToFromVariable__Line`, corresponding `FlowReactivePower*` keys | Variables; separate values at the two ends |
| Full AC bus voltage | `VoltageMagnitude__ACBus`, `VoltageAngle__ACBus` | Variables; magnitude in p.u., angle in radians |
| Power-flow evaluation, when configured | `PowerFlowBranchActivePowerFromTo__Line`, `PowerFlowVoltageMagnitude__ACBus` (AC evaluation) | Auxiliary variables; distinct from optimization results |
| `CopperPlatePowerModel` | No network branch-flow or bus-voltage variables | Single-node balance |

PTDF does not solve explicit bus angles or voltage magnitudes. Do not infer the
optimization formulation from the presence of power-flow auxiliary variables.

### Pick the reader

1. For optimized flows, check the problem's formulation and branch types.
   Look for `PTDFBranchFlow__*` in expressions, or signed DC and directional AC
   keys in variables. For evaluated flows, check auxiliary variables instead.
2. Discover all expected branch types, not just `Line`. For an AC end flow,
   select the end explicitly; the two ends are not necessarily negatives of
   each other because of losses.
3. If the expected key is absent, inspect the stored keys and run configuration.
   Do not substitute a different result kind simply because its name is similar.

```julia
flow_key = "PTDFBranchFlow__Line"
flow_key in PSI.list_expression_names(uc) ||
    error("UC: required expression $flow_key is not stored")
flows = PSI.read_realized_expression(uc, flow_key; table_format = PSI.TableFormat.WIDE)
```

### Reduced networks and flowgate results

- Parallel-branch outputs can use synthetic representative names containing
  `double_circuit`. Do not construct names by concatenating a fixed suffix or
  assume both constituent columns exist. Use the run's network reduction data
  (e.g. PowerNetworkMatrices' `get_component_to_reduction_name_map`) and the
  actual result axis. An equivalent flow is not a measured flow on each
  constituent circuit; do not copy it to every member.
- In v0.38.5, a reported `PTDFBranchFlow` for a named member of a radial or
  degree-two reduction follows that member's native from-to orientation. Align
  signs to the comparison arc before comparing to another result, matrix, or
  flowgate export. Check the producer version for older results and avoid
  applying an orientation correction twice.
- If several stored results map to the same reduced arc, align their signs
  and reconcile them within the study's tolerance before collapsing them.
  Check expected arc coverage after mapping; do not silently keep the first
  column or sum multiple representations of the same flow.
- Keep base-case `PTDFBranchFlow` separate from any stored
  `PostContingencyBranchFlow` expressions. Discover the exact key and inspect
  the axes. Use `LONG` for a branch-by-contingency-by-time result; do not
  interpret the contingency axis as a branch column or a time step.

## Common pitfalls

| Avoid | Do instead |
|---|---|
| Guessing `"UC"` or opening a different execution by accident | List decision problem names and pass the simulation name and execution number when a specific run matters. |
| Assuming the table is wide or concatenating overlapping lookahead windows | Pass `table_format` explicitly and use realized reads for the implemented trajectory. Validate calendar and component coverage before joining. |
| Treating load or availability inputs as dispatch, or evaluated flows as optimized flows | Discover keys in the parameter, variable, expression, or auxiliary list appropriate to the quantity. Report absent required results rather than substituting a similar key. |
| Hard-coding `__Line`, generating `double_circuit` names, or comparing end flows without checking signs | Discover stored keys and use the run's reduction map and directed arcs before matching columns. |
| Using `skipmissing` to remove `NaN`, or replacing unavailable data with zero | Report unavailable values explicitly. Use `isfinite` for required numeric data, guarding for `missing` if the table can contain it. |
| Reading every key in `WIDE` or opening HDF5 inside a loop over components | Batch selected compatible keys by result kind; use `LONG` for multi-axis results and consider preloading repeated decision windows. |

## What changed in v0.38.5

- **Area balance duals:** dispatch was fixed for area-balance formulations.
  Look for `CopperPlateBalanceConstraint__Area` with `list_dual_names` when
  those duals were requested and stored.
- **Curtailment costs:** `CurtailmentCostExpression__RenewableDispatch`,
  when present, now uses time-varying renewable availability. Do not expect
  an older run and a rerun to agree on this cost.
- **AreaPTDF and reductions:** fixes to hydro pump balance and HVDC modeling,
  including retention of HVDC models when reduction merges one endpoint,
  can change dispatch, flows, and which outputs are present in reruns.

Sources: [v0.38.5 release notes](https://github.com/Sienna-Platform/PowerSimulations.jl/releases/tag/v0.38.5),
[tagged result readers](https://github.com/Sienna-Platform/PowerSimulations.jl/tree/v0.38.5/src/simulation),
and [tagged security-constrained model guide](https://github.com/Sienna-Platform/PowerSimulations.jl/blob/v0.38.5/docs/src/how_to/security_constrained_models.md).
