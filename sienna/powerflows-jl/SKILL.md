---
name: powerflows-jl
description: "Run, interpret, and validate PowerFlows.jl AC or DC power flow from a PowerSystems.System. Covers solve_power_flow, solve_and_store_power_flow!, FlowReporting, convergence, and result shapes. Checked against v0.25.0; verify the project pin."
user-invocable: true
---

# PowerFlows.jl Working Reference

## When to use

Use PowerFlows for solved steady-state operating points. It does not choose an
economic dispatch or solve unit commitment. Assemble and validate the system
with the [PowerSystems skill](../powersystems-jl/SKILL.md), and use
[PowerNetworkMatrices](../powernetworkmatrices-jl/SKILL.md) for matrix-level
sensitivities. Check `Base.pkgversion(PF)` before using a signature from the
[public API](https://sienna-platform.github.io/PowerFlows.jl/v0.25.0/reference/api/public/)
or [power-flow tutorial](https://sienna-platform.github.io/PowerFlows.jl/v0.25.0/tutorials/generated_solving_a_power_flow/).

## Choose the model and reporting basis

| Need | Pattern |
|---|---|
| DC angle and active-flow screening | `DCPowerFlow()`. For PTDF-based solves use `PTDFDCPowerFlow()` or `vPTDFDCPowerFlow()` when dense PTDF storage is unsuitable. |
| AC voltages, reactive power, or voltage limits | Start with `ACPowerFlow()` (polar, Newton-Raphson in this version). Confirm formulation, solver, and control compatibility before opting into other methods. |
| Arc totals versus individual branch flows | Use `FlowReporting.ARC_FLOWS` or `FlowReporting.BRANCH_FLOWS` respectively when supported. Match this choice to the monitored elements and ratings. |
| Intentionally write an AC solution into the case | `solve_and_store_power_flow!(model, sys)` mutates the input on convergence and returns a convergence flag. Use ordinary `solve_power_flow` for table output. |

```julia
import PowerFlows as PF

ac = PF.solve_power_flow(PF.ACPowerFlow(), sys)
ismissing(ac) && error("AC power flow did not converge")
ac_flows = ac["flow_results"]

dc = PF.solve_power_flow(PF.DCPowerFlow(), sys, PF.FlowReporting.BRANCH_FLOWS)
dc_flows = dc["1"]["flow_results"]
```

In the documented single-period calls, AC returns a dictionary of tables (or
`missing` on nonconvergence), while DC nests the tables under the time-step
name (`"1"` by default). Discover configured names for multi-period runs.
`"bus_results"` and `"flow_results"` have different keys and columns. Inspect
the returned schema and use the documented units for the pinned version;
never compare branch flow columns with system-base ratings without conversion.

## Validate and avoid common mistakes

- Check dispatch, load, bus types, reference/slack settings, and topology
  before a solve. A DC result is not evidence that reactive limits, voltage
  limits, or AC stability criteria pass.
- Check convergence and required tables before screening. Report failures
  with the case, time step, or contingency ID. Do not replace missing results
  with zero, discard failed cases without reporting them, or reuse a previous
  case's solution as if it were the new result.
- Join by bus or branch identifiers, not row order. Compare signed flows on
  the same reporting basis; AC flows at opposite ends need not be exact
  negatives. Check whether a criterion uses MW or apparent power at either end.
- Prefer documented entry points to `PowerFlowData` internals and in-place
  solver helpers that lack a public stability guarantee. Test a known case
  with expected flow direction, units, and tolerance.
