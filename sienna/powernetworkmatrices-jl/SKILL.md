---
name: powernetworkmatrices-jl
description: "Use PowerNetworkMatrices.jl to build and index Ybus, incidence, PTDF, LODF, VirtualPTDF, and VirtualLODF from a PowerSystems.System. Covers reference buses, connectivity, reductions, and arc versus branch identity. Checked against v0.24.6; verify the project pin."
user-invocable: true
---

# PowerNetworkMatrices.jl Working Reference

## When to use

Use this package for topology matrices and linear network sensitivities. The
[PowerSystems skill](../powersystems-jl/SKILL.md) covers the input data model;
the [PowerFlows skill](../powerflows-jl/SKILL.md) covers solved operating points.

Check `Base.pkgversion(PNM)` and the active project before copying a signature.
The [public API](https://sienna-platform.github.io/PowerNetworkMatrices.jl/v0.24.6/reference/public/),
[matrix and indexing reference](https://sienna-platform.github.io/PowerNetworkMatrices.jl/v0.24.6/reference/network_matrices_overview/),
and [tagged source](https://github.com/Sienna-Platform/PowerNetworkMatrices.jl/tree/v0.24.6)
show which operations are supported by this release.

| Task | Public pattern |
|---|---|
| Inspect topology and connectivity | Build `IncidenceMatrix(sys)` or `AdjacencyMatrix(sys)`; `validate_connectivity` and `find_subnetworks` can diagnose islands on a supported matrix. |
| Build AC nodal admittance | `Ybus(sys)`; identify axes and reductions before passing it on. |
| Read transfer sensitivities | `PTDF(sys)[arc, bus_number]`, or `VirtualPTDF(sys)` when only some rows are needed. |
| Read single arc-outage sensitivities | `LODF(sys)[monitored_arc, outaged_arc]`, or `VirtualLODF(sys)` for on-demand access. |
| Work with a reduced network | Use `get_network_reduction_data` and `get_bus_reduction_map` to recover the original-to-reduced relationship before joining results. |

## Use identifiers, not array positions

```julia
import PowerNetworkMatrices as PNM

ptdf = PNM.PTDF(sys)
arc = first(PNM.get_arc_axis(ptdf))
bus_number = first(PNM.get_bus_axis(ptdf))
factor = ptdf[arc, bus_number]
```

- Arc tuples use `(from_bus_number, to_bus_number)`. Keep that direction
  consistent with base flows and monitored limits. Bus numbers need not be
  consecutive. Do not assume one tuple represents exactly one named branch;
  check parallel circuits and reductions before treating an arc outage as
  an individual facility outage.
- Use `get_arc_axis`, `get_bus_axis`, `get_axes`, and public indexing.
  `get_ptdf_data` and `get_lodf_data` expose the conventional orientation for
  the dense types. Do not read `.data` directly; internal storage can be
  transposed. Avoid materializing virtual matrices to retrieve a small subset.
- Confirm reference buses with `get_ref_bus` and match the slack convention of
  the flow calculation. Keep matrices paired with the topology and reduction
  settings that produced them; rebuild after changes affecting those matrices.

## Validate sensitivity-based screening

A PTDF is an incremental DC sensitivity, not a solved absolute branch flow.
For LODF screening, validate on a small known case by comparing one
non-islanding contingency to an explicit post-outage DC solve using matching
signs, units, and branch scope. Handle topology splits and unsupported or
undefined factors explicitly; never substitute zero. DC sensitivity screening
does not validate reactive power, voltage, or stability criteria.
