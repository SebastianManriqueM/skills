---
name: report-outline
description: Scope and outline technical reports, engineering memos, modeling studies, and feasibility analyses. Use before report drafting or when restructuring a report for its audience, decision, length, and evidence.
---

# Report outline

## Inputs

Read the request, existing report, supplied analysis, reference inventory, and
any organizational template. Resolve only material ambiguity; do not run a long
intake interview when a safe, stated default suffices.

Capture a brief with:

- Working title, reader, reader's prior knowledge, and decision to support.
- Report type: decision memo, study report, feasibility comparison, methods
  proposal, or evidence review.
- In-scope questions and explicit exclusions.
- Inputs and results actually available; confidentiality restrictions.
- Requested formats, output directory, language, citation style, and template.
- Word/page limit, what counts toward it, cutoff date, and deadline if provided.
- Acceptance checks and assumptions requiring confirmation.

Default to a technical decision-maker, English, Markdown, author-date references,
and the smallest complete structure. Do not invent a length or a research cutoff.
Record missing constraints as unspecified rather than facts.

## Procedure

1. Inventory local sources and determine whether a report already exists.
2. Identify the central question and tentative answer supported by available
   evidence. Frame uncertainty explicitly if the answer is not yet established.
3. Choose the structure below; adapt it rather than forcing academic novelty,
   related-work sections, or experiments into every report.
4. Give each section a purpose, key questions, intended claims, source IDs or
   data inputs, approximate length budget, and unresolved gaps. An assertion
   awaiting evidence is a question to investigate, not a drafting instruction to
   present it as true.
5. Plan only useful figures and tables. For each, identify the reader question,
   input data, transformation, units, caption message, and destination section.
   Distinguish data plots from conceptual diagrams.
6. Send evidence gaps to [report-evidence](../report-evidence/SKILL.md).
   Revise the plan if the research contradicts it.
7. Proceed when the brief and plan are adequate. Seek outline approval when the
   user requests it or competing structures would materially change the task.

## Structure choices

| Type | Suggested sections |
| --- | --- |
| Decision memo | Purpose; bottom-line finding; evidence and alternatives; risks; recommendation and next action; references |
| Completed study | Executive summary; objectives and scope; background; data and assumptions; methods; results; interpretation; limitations; conclusions/recommendations; references; optional appendices |
| Methods proposal | Decision/question; scope; available evidence; proposed data and methods; validation plan; risks and open questions; next steps; references |
| Evidence review | Question and scope; search/selection method; source synthesis; agreements and conflicts; evidence limitations; implications; references |
| Feasibility comparison | Criteria and baseline; options; evaluation methods; comparative evidence; sensitivity and risks; recommendation; references |

For mixed audiences, keep the executive summary decision-oriented and put
reproducibility detail in the methods and appendices. A short memo need not have
a title page, abstract, table of contents, or appendix.

## Output contract

Return the brief, a section table, a visual plan (or "none needed"), and prioritized
evidence gaps. Keep these in conversation by default. Persist them only when the
user asks or a long reporting task needs resumable state; then keep them in the
report's own working folder, not among the reference documents.

The section table uses:

`Section | Reader question | Planned content/claims | Evidence/data | Budget | Gap`

The evidence gap list uses:

`Gap ID | Question | Needed source/data | Search direction | Blocking?`

## Gate

Every section advances the stated purpose; results sections have actual input
results; the plan respects the audience and length constraints; and any missing
evidence affecting the conclusion is visible.
