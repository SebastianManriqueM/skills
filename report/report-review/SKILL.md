---
name: report-review
description: Audit technical reports for evidence support, quantitative correctness, methods transparency, conclusions, citations, clarity, and publication readiness. Use for report critique, revision, fact checking, or a final technical-report quality gate.
---

# Report review

Review the draft against its brief, evidence register, claim map, and supplied
data. A self-review is useful but is not independent peer review. Do not claim
that formatting checks establish technical validity.

## Checks

1. **Purpose and structure:** Does the report answer the question for its reader?
   Are required sections and length limits satisfied? Does the summary agree
   with the body?
2. **Evidence:** Check every consequential numerical, comparative, regulatory,
   and causal claim against its actual source. Check quotations and locators.
   Sample lower-risk background claims only if necessary, and disclose that
   coverage. Search for contrary evidence for decision-critical conclusions.
3. **Methods:** Are data, versions, baseline, alternatives, assumptions, system
   boundaries, metrics, validation, and uncertainty clear enough to evaluate?
   Are missing tests or sensitivity cases openly acknowledged?
4. **Quantitative consistency:** Reconcile prose, tables, plots, equations, and
   summary. Check units, signs, totals, percentage denominators, rounding,
   monetary basis, discounting, and any benefit double counting. Recompute only
   when inputs and tools exist; record what actually ran.
5. **Inference:** Do interpretations follow the results? Are limitations,
   unsupported generalizations, scenario dependence, and trade-offs visible?
   Are recommendations proportional to evidence?
6. **Citations:** Verify existence, metadata, keys, placement, exact support, and
   applicable version/date. Do not accept a plausible-looking bibliography.
7. **Style and accessibility:** Apply the
   [house style](../report-drafting/references/technical-style.md). Check defined
   terms, voice/tense, readable tables, captions, alt text, and cross-references.
8. **Publication:** Use [report-publishing](../report-publishing/SKILL.md) for
   output-specific checks. Inspect actual rendered pages when available.

## Finding contract

Return actionable findings using:

`ID | Severity | Location | Problem | Evidence/impact | Required fix | Status`

- `blocking`: fabricated/unsupported decisive claims, wrong results, invalid
  citations, materially misleading conclusions, or an unusable requested file.
- `major`: missing methodological basis, material caveat, source applicability,
  or explanation needed for the decision.
- `minor`: localized clarity, presentation, or consistency defect.

Use statuses `open`, `resolved`, or `accepted limitation`. A blocking finding
cannot be converted to an accepted limitation while still calling the document
final; the affected claim must be fixed/narrowed or the document labeled draft.

## Revision loop

1. Fix blocking and major findings before cosmetic edits.
2. Integrate answers into the relevant report section, not just a response note.
3. If a requested experiment, dataset, or result does not exist, record it as
   unresolved work. Do not invent it, promise it was run, or silently ignore it.
4. Preserve supported content. Do not change values or citation keys merely to
   improve phrasing.
5. Recheck the changed claim and dependent tables/summary/conclusions. Record
   the disposition and any remaining risk.
6. Stop after at most three review/revision rounds unless more are requested.
   If evidence or tools prevent closure, report the blocker and deliver only a
   labeled draft or checked source as appropriate.

## Readiness verdict

Return `ready`, `draft with blockers`, or `source checked; export unverified`.
State evidence-check coverage, numerical checks, citation checks, builds, and
visual inspections separately. "No findings" without stating coverage is not
a publication-readiness verdict.
