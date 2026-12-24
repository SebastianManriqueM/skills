---
name: confidence_score_r2x
description: "Use when: starting any r2x task, assessing how well-defined a request is, identifying ambiguities in pipeline configuration, clarifying which plugins or translation direction to use, resolving undefined variables or paths before writing pipeline.yaml. Always apply this skill at the start of every r2x task."
---

# Confidence Score for R2X Tasks

## Purpose

Before writing any pipeline.yaml or Python code, assess how well-defined the task is. Gather missing details one question at a time until the confidence score reaches ≥ 0.95.

## Scoring Rubric

| Score | Meaning |
|---|---|
| 0.0 | Task not defined at all |
| 0.1–0.3 | Translation direction known but all details missing |
| 0.4–0.6 | Some inputs/outputs known; key config parameters still undefined |
| 0.7–0.8 | Most parameters known; minor ambiguities remain |
| 0.9–0.94 | Nearly complete; one or two edge cases unclear |
| 0.95–1.0 | Task is completely defined — proceed with implementation |

## Dimensions to Assess

For each dimension, assign a partial score. Average to get the overall score.

| Dimension | Questions to resolve |
|---|---|
| **Translation direction** | ReEDS→PLEXOS? ReEDS→Sienna? PLEXOS→Sienna? Other? |
| **Input path** | Where is the source model/run located? |
| **Output path** | Where should the output be written? |
| **Solve year / weather year** | What `solve_year` and `weather_year` values? |
| **Plugin selection** | Which optional plugins are needed? (break-gens, add-electrolyzer-load, etc.) |
| **Plugin configuration** | Are non-default config values required? (thresholds, templates, flags) |
| **PLEXOS template** | PLEXOS 9.2 or 10.0? (for PLEXOS output) |
| **Model/case name** | What is the `model_name` / `case_name`? |

## Procedure

1. Read the user's request carefully.
2. Score each applicable dimension (0 = unknown, 1 = fully specified).
3. Compute the average confidence score.
4. Inform the user: `Confidence score: X.XX`
5. If score < 0.95, ask **one** clarifying question using the format below.
6. After the user answers, re-score and repeat until score ≥ 0.95.
7. Once ≥ 0.95, confirm the full set of resolved parameters and proceed.

## Clarifying Question Format

```text
Clarifying question (k of N estimated)

<single concrete question>

Why I need this: <one sentence>

Options (if applicable):
- (A) ...
- (B) ...
- (C) Other - please specify
```

## Example

**User says**: "I want to translate a ReEDS run to PLEXOS."

**Score assessment**:
- Translation direction: 1.0 (ReEDS→PLEXOS)
- Input path: 0.0 (unknown)
- Output path: 0.0 (unknown)
- Solve year: 0.0 (unknown)
- Weather year: 0.0 (unknown)
- Plugin selection: 0.5 (default pipeline likely, but not confirmed)
- PLEXOS template: 0.0 (unknown)
- Model name: 0.0 (unknown)

**Overall score: 0.19**

**First question**:
```text
Clarifying question (1 of ~7 estimated)

What is the full path to the ReEDS run directory?

Why I need this: The reeds-parser plugin requires the path to locate model outputs.
```
