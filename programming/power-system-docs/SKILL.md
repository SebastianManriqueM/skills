---
name: power-system-docs
description: 'Design, write, or review documentation for power and energy systems software in Python or Julia. Use for optimization formulations, grid simulation tutorials, solver and data references, model translation guides, GUI/API workflows, single-line diagrams, and dispatch plots. Not for running studies or changing model code alone.'
---

# Power system documentation

Start with one sentence: **After this page, [reader] can [task] on [case] and verify [observable result].**
For reviews, use that sentence as the acceptance test. Report the first broken step, evidence, reader impact, and smallest correction.

Consult [repository patterns](references/repo-patterns.md) when choosing a precedent: Tulipa for model options, PowerSimulations for formulation selection, VeraGrid for GUI/API parity, R2X for translation boundaries. Verify behavior against the project being documented, not the precedent.

## 1. Documentation organization & information architecture

Preserve existing navigation names. Organize by reader intent, not source directories. Start with linked headings for a small library; promote them to sections when they have independent entry points.

| Section | Create it when the reader needs to... | Include, in order |
|---|---|---|
| Getting Started | Verify an installation before choosing a study | Supported environment, solver/plugin check, bundled case, first result |
| Tutorials | Learn a workflow through a guided case | Baseline, one change, comparison, next lesson |
| How-To Guides | Complete a known task without taking a course | Task title, prerequisites, steps, check, symptom and recovery |
| Concepts & Mathematical Formulation | Understand why results differ or reproduce a method | Physical system, assumptions, notation, equations, limitations, citations |
| Reference | Look up exact contracts | Public API by task, input schema, valid combinations, result fields and errors |

- If several studies share a concept (e.g., per-unit conversion), explain it once. Separate the formal derivation when it interrupts the workflow. Keep assumptions that affect a decision beside that decision.
- Bridge research and operations in both directions: link each formulation to a configuration, sample input and result; link the workflow back to the equation and cited method. State where the implementation departs from the paper.
- Put repeated failures in troubleshooting, linked at the failing step. Separate contributor internals from public reference. Add each new page to navigation and give it a next action.

## 2. Translating code capabilities into user-facing docs

1. Identify the release, environment, docs build, navigation and generated files. Compare public exports, signatures, GUI labels and registered commands with tests and example data at that revision.
2. Trace one small case from loader or editor through validation, model selection and execution to the result reader or exporter. Check schema defaults against overrides in constructors, presets and plugins.
3. Build a working table: `Reader goal | public action | required fields + units | default/override | supported combinations | observable result | source/test`. Name the page after the goal. Publish internal names only if readers must configure, query or diagnose them.
4. Document the relevant contract below. Distinguish unsupported combinations from untested ones; flag conflicting evidence rather than guessing.

| Capability | Trace and document | Verify before interpreting results |
|---|---|---|
| Optimization | Asset type + formulation + network + services; objective units, bounds, commitment domain, initial/terminal conditions, solver class and gap settings | Termination **and** feasible solution status; check balance including losses, storage and slack as modeled. Report a feasible incumbent separately from proven optimality. |
| Grid simulation | Snapshot vs. series, slack/reference bus per island, controls, initialization, tolerance, fallback methods | Convergence and residual for each relevant island/step; then voltage and loading limits. A converged case can still violate ratings. |
| Translation | Direction and versions; source key -> conversion/default -> target field; IDs, relationships, dropped features, export prerequisites | Reopen the output if exporting. Compare counts, connectivity, capacities on a common base and time coverage. Explain expected aggregation. |
| GUI/API | Starting project and selection, exact menu/control, apply/save behavior, public call if equivalent, live session vs. standalone | Locate the same bus, scenario, timestamp and quantity in both results. State if an action edits only the view or requires a rerun. |

Use this field template for inputs and outputs:
`Name | type/shape and index order | unit/base and sign | required when | omitted vs. null vs. zero | valid range | example`.
For time series, add timestamp convention, timezone, interval length, horizon, missing-data behavior and representative-period weights where applicable.

## 3. Splitting tutorials & explaining code examples

- Teach the smallest complete case first. Then change one assumption, compare against the baseline, and only then introduce a larger dataset, rolling horizon or automation.
- **Keep together** steps that answer one question in one environment, including alternative settings compared on the same case. Reset mutable state between runs.
- **Split** at a new outcome, prerequisite, interface, license, dataset or execution model. If a page consumes prior work, provide a fixture or an exact recreation step. Never require a hidden notebook session.

Use this page template:

1. **Goal and limit:** state what the case proves and what it cannot prove.
2. **Start:** give the environment, imports, data source, working directory and solver or plugin setup. Include a runnable path without ellipses.
3. **Why -> action -> check:** explain the decision before each short block. Comment only non-obvious choices, such as converting a rating to the system base. Keep prompts and output separate from copyable scripts.
4. **Interpret:** show an actual short table, assertion or plot; point to the row, interval or curve that answers the question. Use tolerances for numerical checks and invariants when multiple optima exist.
5. **Recover and continue:** give one likely symptom, diagnostic and correction. Link the next task and exact reference. Label schematic output; never fabricate a run.

## 4. Language & writing style

- Use direct instructions and descriptive titles ("Check line loading after an outage"). Define acronyms on first use. Match UI labels and identifier case exactly. Use one term per concept; distinguish a model region from an electrical bus.
- Separate asset, parameter, decision and result: generator `G1`, nameplate capacity, scheduled active power, solved dispatch. Do not call a thermal unit a binary variable.
- Use MW for active power, Mvar for reactive power, MVA for apparent power and MWh for energy. State the base MVA and relevant voltage base for p.u. data. Define positive injection, charging and branch orientation before showing negative values.
- Define sets, indices, parameters, decision domains and units before LaTeX equations. Use consistent subscripts and upright units. Example: \(E_t = P_t \Delta t\) gives interval energy in MWh for average MW and duration in hours, not storage state of charge. Apply occurrence weights separately when aggregating representative periods.
- For each equation, identify when it applies, boundary cases, the corresponding input and an observable consequence. Use the site's math delimiters and cross-references; never paste equations as screenshots.

## 5. Diagrams, plots & rendering

| Reader question | Choose | Show |
|---|---|---|
| What is electrically connected? | Single-line diagram | Bus IDs and kV levels, transformers, switches and open points, reference bus, device symbols and legend. Distinguish reference arrows from solved flows. |
| Which transformations are supported? | Workflow or architecture diagram | Directed parser -> system -> transform -> exporter edges, artifact labels and optional boundaries. Never imply a reverse conversion without evidence. |
| Where is the network stressed? | Network graph or map | Fixed layout across scenarios, node/edge encodings, loading denominator, outage state and timestamp. Label schematic vs. geographic coordinates. |
| When did dispatch change? | Aligned time-series panels | Step traces for interval schedules; stack only additive quantities. Overlay demand on a compatible basis. Separate MW from stored MWh and show charging sign. |

- Prefer text-based Mermaid for supported workflows and SVG for precise electrical symbols. If the renderer lacks support, export a static figure and keep its source. Crop PNG screenshots to the relevant control; repeat the action in text.
- Generate plots from the documented fixture with the project's Matplotlib, Plots.jl or Makie setup. Keep the generation command, data selection, seed for randomized layouts, dimensions and output path reproducible. Label axes with units and time basis; use consistent series order and scales.
- Combine a colorblind-safe palette with line styles, markers or labels. Check legends, text, transparent backgrounds and contrast at page width in light and dark themes. Give alt text plus a caption explaining the takeaway; supply values or a table when precision matters.
- Inspect the actual build: Documenter.jl `pages`, named `@example` blocks and `@docs`/`@autodocs`; Sphinx `toctree`, math and autodoc extensions; MkDocs `nav` and configured plugins; Quarto sidebar, execution and cache settings. Edit Literate scripts or notebooks upstream of generated pages. A successful render alone does not prove examples ran.

## 6. Do's and don'ts

| Check | Don't | Do |
|---|---|---|
| Scope | "Simulate the grid" | "Run a snapshot power flow on the three-bus case." |
| Units | "The battery supplies 10 MW of energy." | "At 10 MW for 30 minutes, it delivers 5 MWh at the grid connection." |
| Assumptions | "All generators have start-up costs." | "Check whether the selected formulation models starts and the case supplies costs." |
| Results | "The solver finished, so the schedule is optimal." | "Check termination, solution availability and the reported gap." |
| Translation | "The file exists; conversion succeeded." | "Reopen it and verify the load is attached to the expected bus." |
| Visuals | "Click the green button below." | "Name the control and describe the result that should appear." |

Before handing off:

- [ ] Follow navigation from a clean start. Run examples in order without inherited state; compare outputs and units to the stated checks.
- [ ] Check one failure path and every claim about defaults, compatibility and unsupported features against the target revision.
- [ ] Run the repository's docs checks. Inspect links, generated API entries, equations, plots and screenshots in the rendered pages.
- [ ] Report what was verified and what remains untested, especially licensed solvers, unavailable data or GUI-only steps.
