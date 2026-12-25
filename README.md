# Skills for AI assistants

This repository collects reusable workflows, coding standards, and domain
references for AI assistants working on software, power-system studies, and
technical reports. Each skill has a `SKILL.md` that explains when to use it
and how to verify the work.

## How to use this catalog

Pick the skill that matches your task and give your assistant its `SKILL.md`
along with the goal, relevant files, and expected result. Combine skills when
they cover different parts of the work: for example, use the debugging workflow
to isolate a failed power-flow calculation and the PowerFlows.jl reference to
check solver inputs and outputs. If the task is underspecified, start with the
matching scoping skill.

## Software engineering

| Skill | Use it to |
| --- | --- |
| [Debugging workflow](programming/debugging-workflow/SKILL.md) | Reproduce and isolate Python or Julia failures, then verify the fix. |
| [Backend performance](programming/backend-performance/SKILL.md) | Choose representative workloads, profile bottlenecks, and compare benchmarks. |
| [Python performance measurement](programming/python-performance-measurement/SKILL.md) | Time Python workloads, profile CPU costs, and trace allocations. |
| [Julia performance measurement](programming/julia-performance-measurement/SKILL.md) | Benchmark warmed Julia workloads and measure time and allocations. |
| [Multi-module changes](programming/multi-module-changes/SKILL.md) | Deliver tested changes across module boundaries while protecting callers and stored data. |
| [Python implementation](programming/python-code-implementation-workflow/SKILL.md) | Build and refactor in tested slices, verify dependency APIs, and measure performance. |
| [Python documentation](programming/python-documentation-workflow/SKILL.md) | Write and review NumPy-style docstrings and Markdown documentation. |
| [Power system documentation](programming/power-system-docs/SKILL.md) | Design and review Python and Julia guides for power models, simulations, translators and GUI/API workflows. |
| [infrasys data models](programming/infrasys-data-models/SKILL.md) | Build, validate and optimize Python power system graphs, time series and import/export adapters. |
| [Julia programmer](programming/julia-programmer/SKILL.md) | Write idiomatic Julia with stable APIs, focused tests, and comparable benchmarks. |
| [Julia docstrings](programming/julia-docstring-jump-style/SKILL.md) | Document Julia APIs using JuMP-style conventions. |
| [GitHub commit and push](github/github-commit-push-workflow/SKILL.md) | Prepare focused Conventional Commits and push branches using GitHub CLI. |

## Power systems and energy modeling

| Skill | Use it to |
| --- | --- |
| [PowerSystems.jl](sienna/powersystems-jl/SKILL.md) | Build, inspect, and edit Sienna system models, components, and time series. |
| [PowerSimulations.jl](sienna/powersimulations-jl/SKILL.md) | Read and interpret saved simulation results. |
| [PowerFlows.jl](sienna/powerflows-jl/SKILL.md) | Run AC or DC power flows and check convergence and results. |
| [PowerNetworkMatrices.jl](sienna/powernetworkmatrices-jl/SKILL.md) | Build and index network matrices and sensitivity factors. |
| [PowerGraphics.jl](sienna/powergraphics-jl/SKILL.md) | Plot time series and aggregated Sienna results. |
| [PlexosDB API](plexosdb/plexosdb_api/SKILL.md) | Work with PLEXOS XML and SQLite model data through the public API. |
| [GAT for PLEXOS](gat/gat-plexos/SKILL.md) | Analyze, export, and plot PLEXOS simulation results. |
| [NERC reliability standards](sienna/nerc-reliability-standards/SKILL.md) | Check which standards and clauses apply when writing study methodology. |

### Task scoping

These skills help identify missing inputs, assumptions, and acceptance criteria
before writing code or running a study:

- [Sienna](sienna/confidence-score-sienna/SKILL.md) — study goals, package versions, inputs, and validation.
- [PlexosDB](plexosdb/confidence_score_plexosdb/SKILL.md) — model paths, edit scope, and expected changes.
- [GAT](gat/confidence_score_gat/SKILL.md) — analysis choices, exports, and plots.
- [R2X](r2x/confidence_score_r2x/SKILL.md) — translation direction, plugins, and pipeline inputs.

## High-performance computing

- [NLR HPC](hpc/nlr-hpc/SKILL.md) — use Kestrel, request Slurm resources, manage
  storage and modules, and monitor jobs.
- [Torc workflows](hpc/torc-workflow/SKILL.md) — configure, submit, monitor, and
  recover Slurm workflows for workloads such as R2X translations and PLEXOS runs.

## Reporting and visualization

- **Technical reports:** [outline](report/report-outline/SKILL.md) the work,
  [verify evidence](report/report-evidence/SKILL.md),
  [draft](report/report-drafting/SKILL.md),
  [review](report/report-review/SKILL.md), and
  [publish](report/report-publishing/SKILL.md) in Markdown, LaTeX, or Word.
- [Scientific writing](report/scientific-writing/SKILL.md) — write and revise
  research manuscripts, from abstracts and methods to results and discussion.
- [Large-scale Python maps](programming/python-large-scale-map-creation/SKILL.md)
  — build and validate interactive geographic and network visualizations.
- [Mermaid diagrams](mermaid-chart-authoring/SKILL.md) — choose and render
  diagrams for architecture, data flows, and workflows.