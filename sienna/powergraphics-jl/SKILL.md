---
name: powergraphics-jl
description: "Visualize Sienna results with PowerGraphics.jl: select CairoMakie or PlotlyLight, plot validated time series or aggregated results, and export plots or reports. Checked against v0.22.1; verify the project pin."
user-invocable: true
---

# PowerGraphics.jl Working Reference

## When to use

Use this package to present operational results or prepared time series. Use
the [PowerSimulations skill](../powersimulations-jl/SKILL.md) to discover and
read saved result keys first; PowerGraphics does not recover missing results
or decide how to aggregate a screening study. Check `Base.pkgversion(PG)` and
the [public API](https://sienna-platform.github.io/PowerGraphics.jl/v0.22.1/reference/public/)
and [backend guide](https://sienna-platform.github.io/PowerGraphics.jl/v0.22.1/how_to_guides/backends/).
Do not assume older versions use the same plotting backends or signatures.

| Need | Public pattern |
|---|---|
| Static PNG, SVG, or PDF | Load `CairoMakie` before or alongside `PowerGraphics`; use non-`_plotly` plotting functions. |
| Interactive HTML | Load `PlotlyLight`; use the `_plotly` variants and request HTML, not PNG/PDF. |
| Explicit, auditable traces | `plot_dataframe(df)` with a `DateTime` column, or `plot_dataframe(df, time_range)` with a separate time axis. Each row is a time period and each plotted column a trace. |
| Package-specific result visualizations | `plot_results` takes a supported `Dict{String, DataFrame}` adapted through PowerAnalytics; `plot_fuel` supports `InfrastructureSystems.Results` inputs for fuel aggregation. `plot_powerdata` accepts prepared `PowerAnalytics.PowerData`. |
| Add to a plot or export a report | Use the matching `plot_…!` variant and its backend. `report` needs Weave and a `.jmd` template; consult the tagged API for dependencies and export options. |

```julia
import CairoMakie
import PowerGraphics as PG

PG.plot_dataframe(
    wide_flow_table;
    stack = false,
    set_display = false,
    save = output_path,
    format = "png",
    title = "Monitored branch flows (MW)",
)
```

## Prepare and check the data

- Select realized intervals when presenting implemented operations, unless
  the chart explicitly shows forecasts or lookahead. Convert long-form result
  tables to the expected trace shape first; check timestamp order, identical
  grids when comparing cases, and uniqueness per timestamp and trace.
- Label units, direction, case, and any aggregation. Do not stack signed
  branch-flow traces by default. Set `combine_categories` deliberately for
  category-capable plots; aggregated categories cannot preserve individual
  component labels. Do not pass an arbitrary solver result dictionary to
  `plot_results` merely because its Julia type matches.
- Keep missing and failed results distinguishable from zeros. Render a
  representative figure in the intended environment and verify the saved
  file, traces, legend, limits, and backend-specific format.
