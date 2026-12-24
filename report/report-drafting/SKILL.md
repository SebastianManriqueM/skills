---
name: report-drafting
description: Draft and revise clear, precise technical-report prose, tables, equations, and figure captions from a brief and verified evidence. Use for engineering reports and memos, executive summaries, methods/results sections, and technical writing style.
---

# Report drafting

Read the brief, outline, source register, and claim map before writing. Apply the
local [technical writing style guide](references/technical-style.md). Its
[research basis](../../REPORT-WRITING-SOURCES.md) identifies the external guidance
and deliberate policy choices.

## Drafting sequence

1. Preserve existing user-written content unless the task calls for revision.
   Choose one canonical editable source; do not independently rewrite separate
   Markdown, LaTeX, and Word versions.
2. Draft data/assumptions, methods, results, and discussion first. For evidence
   reviews or proposals, use the appropriate outline rather than pretending
   tests or model runs have been completed.
3. For each paragraph, state a useful point, give its evidence or reasoning,
   and explain its relevance. Avoid source-by-source summaries when synthesis
   answers the question better.
4. Cite substantive external claims near the statement, with page/section/table
   locators where relevant. Keep stable verified citation keys for conversion.
5. Write conclusions and recommendations only from evidence in the body. State
   trade-offs, confidence, conditions, and needed next work.
6. Write the executive summary last: purpose, approach, key findings, material
   uncertainty, decision implication, and next action. It must stand alone,
   define uncommon acronyms, and introduce no new evidence.
7. Check technical consistency and send the draft to
   [report-review](../report-review/SKILL.md) before publishing.

## Methods and results

Describe enough to reproduce or evaluate the work: data source/version, period,
system boundary, baseline and alternatives, assumptions, method/model/version,
constraints, metrics, validation, and sensitivity analysis when available.
Record solver settings and execution details only if supplied or verified.

Present results separately from interpretation. Keep actual, forecast,
simulated, and illustrative values distinguishable. Report uncertainty in terms
appropriate to the method; never invent a confidence interval or imply
statistical significance without the underlying analysis.

For transmission-benefit work, when applicable:

- Specify study years, time resolution, topology, resource/load assumptions,
  weather/scenarios, and treatment of reliability events.
- Define the counterfactual and comparison consistently across benefits.
- Distinguish power from energy, risk metrics from expected quantities, and
  physical outcomes from their monetary valuation.
- State currency, price year, real/nominal basis, discount rate, timing, and
  aggregation. Investigate overlap before summing benefits.
- Separate compliance statements from engineering judgments and guidance.

## Equations, tables, and visuals

- Use only equations supported by inputs or a justified derivation. Define each
  symbol, unit, index, boundary, and assumption; check dimensional consistency.
- Generate quantitative plots only from actual supplied/verified data. Preserve
  the data and transformation procedure. Do not use AI-drawn plots as evidence.
- Label conceptual diagrams as conceptual; do not imply simulation results.
- Tables need descriptive headers, units, scenario/baseline labels, and sources.
  Distinguish zero, missing data, and not applicable. Preserve input precision;
  round only for presentation and explain consequential rounding.
- Captions should identify the comparison, source, and main reading aid without
  overstating the result. Reference each useful figure/table in the text.
- Provide meaningful alt text and labels; do not communicate a distinction
  through color alone. Do not force all supplied visuals into the report.

## Output

Write the requested editable source and any supporting assets in the agreed
report directory. Keep provisional gaps visibly labeled in drafts, for example
`[EVIDENCE NEEDED: verify base-year monetary values]`. Do not leave such markers
in a report labeled final.

For Markdown-to-Word/LaTeX workflows, follow the source conventions in
[report-publishing](../report-publishing/SKILL.md) so citations, mathematics, and
headings survive conversion.
