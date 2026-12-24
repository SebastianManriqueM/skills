---
name: confidence_score_gat
description: "Use when: starting a GAT Grid Analysis Toolkit task involving PLEXOS Solution.zip results, CSV exports, dispatch or transmission plots, category mappings, or analysis scripts. Scores task definition and asks one clarifying question at a time so no material analysis choice is assumed."
argument-hint: "Describe the GAT analysis request, known result paths, outputs, and constraints."
user-invocable: false
---

# GAT Task Confidence Score

Use this skill before planning or editing a GAT analysis artifact, and again after every user clarification. It prevents an analysis script from silently selecting a model result, data table, aggregation, time window, output location, or visualization convention.

## Rubric

Score each dimension from zero through its listed weight, then report the rounded total.

| Dimension | Weight | Full-credit evidence |
|---|---:|---|
| Input results | 0.22 | Exact `Solution.zip` or `.duckdb` path(s), expected model year/scenario, and whether multiple rolling-horizon files apply. |
| Analysis objective | 0.20 | Requested dataset, metric, calculation, or question is explicit. |
| Output contract | 0.18 | CSV and/or plot format, output path, filename, and required columns or visual characteristics are known. |
| Aggregation and mapping | 0.14 | Entity, region, technology, category map/palette, and treatment of storage/VRE are defined where relevant. |
| Time and units | 0.10 | Time window, resolution, timezone assumptions, and desired units are defined where relevant. |
| Artifact and environment | 0.08 | Script versus reusable module, target path, and project Python environment are known. |
| Acceptance criteria | 0.08 | Concrete checks such as expected rows, columns, plot dimensions, or a reference total are known. |

## Required Response

Start every response with:

```text
Confidence: 0.XX / 1.00 - [one sentence naming the decisive known and unknown details]
```

Then apply exactly one threshold rule:

- **0.00-0.84:** Ask exactly one concrete clarifying question. Do not plan or edit yet.
- **0.85-0.94:** Ask exactly one concrete clarifying question and offer an explicit proceed-with-assumptions option.
- **0.95-1.00:** Present the implementation plan and ask for confirmation before editing, unless the user already explicitly authorized implementation.

## Clarifying Question Template

Use this format whenever the score requires clarification. Include exactly one question; the options must answer that same question.

```text
Clarifying question ([current question] of [estimated total])

[One concrete question about the highest-impact missing detail?]

Why I need this: [One sentence explaining how the answer changes the analysis or output.]

Options:
- (A) [Likely answer]
- (B) [Alternative answer]
- (C) Other - please specify

[Only for scores from 0.85 to 0.94: “Or reply ‘proceed with assumptions’ and I will list the assumptions before implementing.”]
```

## Question Discipline

- Ask the missing detail with the highest impact on correctness first; normally this is the exact input path, then the desired output contract.
- Ask only one question in a reply. Options may be offered, but they must answer the same question.
- Recompute the score after every answer. Do not inflate partial information into full credit.
- When proceeding with approved assumptions, list them in the plan and make them visible in the final summary.
- Do not ask a question whose answer can be verified cheaply from a user-supplied file path, such as whether that path exists or which report tables it contains.

## PLEXOS-Specific Checks

- Confirm whether the input is a native PLEXOS `Solution.zip` or an existing converted `.duckdb` cache.
- For a ZIP, do not presume its sibling `.duckdb` cache may be overwritten; ask before enabling forced reconversion.
- For plots, confirm the metric and data orientation needed by the selected public GAT plotting function.
- For CSV, confirm whether the expected shape is entity/category rows by timestamps, or a reshaped tidy table.