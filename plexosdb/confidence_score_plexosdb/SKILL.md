---
name: confidence_score_plexosdb
description: "Use when: starting any PlexosDB task; assessing whether a PLEXOS XML/SQLite request is defined; resolving model paths, versions, mutation scope, classes, collections, properties, scenarios, and expected outcomes before writing or running code. Always apply this skill at the start of every PlexosDB task."
---

# Confidence Score for PlexosDB Tasks

## Purpose

Before inspecting task-specific files, writing Python, or mutating a PLEXOS database, assess whether the requested behavior is defined. Never infer a missing PLEXOS domain decision. Ask one question at a time until the confidence score is at least 0.95.

## Scoring Rubric

| Score | Meaning |
|---|---|
| 0.00 | No actionable task is defined. |
| 0.01-0.30 | Goal is known, but the source, target, or requested operation is unknown. |
| 0.31-0.60 | Inputs and goal are partly known; important PLEXOS model details remain ambiguous. |
| 0.61-0.80 | The operation and artifacts are mostly known; a mutation rule, validation outcome, or edge case is unclear. |
| 0.81-0.94 | One or two material decisions remain unresolved. |
| 0.95-1.00 | The task is sufficiently defined to proceed without assumptions. |

## Dimensions to Assess

Score each applicable dimension from 0 to 1, then calculate the arithmetic mean of only the applicable dimensions. An explicitly irrelevant dimension receives `N/A`, not a score.

| Dimension | Required details |
|---|---|
| Goal | Read, create, transform, validate, compare, repair, or document behavior and success condition. |
| Source artifact | Exact XML/SQLite path, or confirmation that a new in-memory/file database is intended. |
| Output and overwrite policy | Exact output path, whether inputs may be changed, and backup expectations. |
| PLEXOS version/schema | Required PLEXOS version or confirmation to preserve the source schema/version. |
| Target entities | Object names plus `ClassEnum`, `CollectionEnum`, category, membership, property, or attribute details relevant to the task. |
| Scenarios and time range | Applicable scenario(s), category/priority expectations, bands, date range, and data files/timeslices. |
| Data semantics | Units, values, constraints, and any expected behavior for missing, duplicate, or invalid records. |
| Validation | Observable expected output, test fixture, query, or database validation rule. |

## Procedure

1. Restate the known details and list only applicable dimensions.
2. Assign each a score and report `Confidence score: X.XX`.
3. If the score is below 0.95, ask exactly one question using the format below. Select the unresolved dimension that most constrains safe implementation.
4. Wait for the user's answer. Do not ask compound questions, inspect task artifacts, edit files, or execute task-specific commands while waiting.
5. Re-score after each answer and repeat until the score is at least 0.95.
6. Once the threshold is reached, state the resolved parameters and proceed with the appropriate PlexosDB and Python workflow skills.

## Clarifying Question Format

```text
Confidence score: X.XX

Clarifying question (k of approximately N)

<one specific question>

Why I need this: <one sentence explaining the implementation decision it controls.>

Options (when helpful):
- (A) ...
- (B) ...
- (C) Other - please specify
```

## Example

**User request**: "Add a generator property to the model."

Applicable scores: goal `0.5`; source artifact `0.0`; output/overwrite `0.0`; schema `0.0`; target entities `0.1`; scenarios/time range `0.0`; data semantics `0.0`; validation `0.0`. Overall: `0.08`.

```text
Confidence score: 0.08

Clarifying question (1 of approximately 7)

What is the exact path to the source PLEXOS XML or SQLite database?

Why I need this: The agent must identify the model schema and preserve the correct database rather than create or alter the wrong artifact.
```