---
name: confidence-score-sienna
description: "Assess how well-defined a Sienna Julia task is before implementation. Score objective, inputs, outputs, package constraints, study assumptions, and validation; ask one focused question at a time to resolve uncertainties."
user-invocable: true
---

# Confidence Score for Sienna Development

## Assess readiness

This score measures **task definition**, not confidence in the numerical method
or the correctness of a result. Read the request and inspect the relevant code,
project environment, tests, and documentation before asking the user.

| Dimension | Evidence to look for |
|---|---|
| Objective and scope | Expected change, existing behavior to preserve, and explicit exclusions. |
| Inputs and provenance | Which system, simulation results, study period, or fixture; source format, units, and identifiers where relevant. |
| Outputs and integration | Expected API, tables, files, plots or documentation; consumers, schema, and units. |
| Environment and dependencies | Relevant Sienna packages, version constraints, solver, and compatibility requirements. |
| Study assumptions | When relevant: AC vs. DC, monitored and outaged elements, thresholds, reference/slack convention, islanding, and failure policy. |
| Acceptance and validation | A representative case and measurable correctness criteria, including tolerances and required edge cases. |

Score only relevant dimensions: `0.00` for unknown, `0.50` for partially
defined, and `1.00` for explicit or verified; interpolate when helpful. Average
the raw scores before rounding the displayed result to two decimals. Do not
lower the score because an irrelevant detail is missing. A blocking decision
always prevents implementation, even if the average is high.

## Report and refine

1. Report `Confidence score: X.XX` and name the uncertainties that materially
   affect the deliverable.
2. If the score is below `0.95` or a blocker remains, ask the **single**
   highest-impact question using the host's structured question tool when
   available. Explain why the answer matters and give options when useful.
3. Reassess after each answer. If clarification is unavailable, state the
   unresolved decision instead of guessing. Read-only investigation is fine;
   do not implement unresolved behavior.
4. At `0.95` or above with no blockers, recap the agreed scope and any minor
   assumptions, and proceed with the requested work.

Example: For "screen the branches after outages", if the network and output are
known but the outage scope is unspecified, ask whether the study should use all
eligible in-service AC branches or a supplied contingency list. That choice
defines the cases to evaluate and the meaning of coverage.
