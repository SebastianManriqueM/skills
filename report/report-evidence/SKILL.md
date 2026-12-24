---
name: report-evidence
description: Research and verify evidence for technical reports using local references, primary web sources, and supplied data. Use for literature synthesis, citation checking, claim traceability, regulatory context, or missing-evidence investigation.
---

# Report evidence

## Evidence rules

Local analysis is the source for project results. External references can explain
methods and context but cannot establish that this project achieved a result.
Prefer primary technical publications, standards, official orders/tariffs,
original datasets, and documented model output over summaries and marketing.

Read relevant passages, not just search snippets. An abstract supports only what
it states; do not infer methodological details or performance from it.
Distinguish inaccessible evidence from verified evidence.

## Procedure

1. Read the brief and gaps from [report-outline](../report-outline/SKILL.md).
2. Search [local transcriptions](../../../mds) with targeted terms and bounded
   reads. Verify uncertain tables, equations, figures, and page locators in the
   [source PDFs](../../../refs). Text line numbers are not PDF page numbers.
3. Research only the gaps needing outside evidence. Use focused public queries,
   respect the requested cutoff, and record the search date. Do not transmit
   unpublished results or sensitive source text to external services.
4. Open candidate sources and verify identity, publication/version date,
   relevant content, applicability, and authority. For time-sensitive claims,
   check amendments, supersession, and effective dates.
5. Assign stable source IDs and citation keys. Add a bibliography entry only
   after verifying its metadata; omit unknown DOI, author, or date fields rather
   than guessing. If an undated source is used, say so.
6. Map substantive claims to exact supporting passages or supplied data.
   Verify every numerical value, equation, comparison, and compliance claim.
7. Synthesize sources by question: agreements, disagreements, assumptions,
   scope, and limitations. Seek disconfirming evidence for consequential claims.
   Do not pad the bibliography to meet an arbitrary citation quota.
8. Return the evidence handoff to [report-drafting](../report-drafting/SKILL.md).

## Handoff contracts

Use tables in conversation for small reports. For a long report, persist the
same fields as `sources.json` and `claims.json` in its working directory only
when needed or requested.

Source register fields:

`id | citation_key | title | author/organization | issued/version |
URL or local path | verified locator | accessed date | authority |
verification status | relevance/limitations`

Claim map fields:

`id | claim text | section | kind | source IDs/data paths | exact locators |
calculation/procedure | support status | caveat/action`

Kinds: `sourced fact`, `supplied result`, `derived calculation`, `assumption`,
`interpretation`, or `recommendation`.

Support statuses: `verified`, `partial`, `unverified`, or `contradicted`.
An assumption may be disclosed and justified but is not a measured result.
Recommendations and interpretations must link to their supporting reasoning;
a citation alone does not turn a recommendation into a fact.

For calculations, record inputs, units, formula, rounding, and reproducible
procedure. Never imply that a computation ran if it did not.

## Handling gaps and disagreement

- Unavailable source: record the failed access and ask for the document if it is
  essential. Do not fabricate a citation from the URL or title.
- Insufficient evidence: narrow or qualify the claim, or label an unresolved
  draft gap. Do not promote uncertainty into a confident conclusion.
- Conflicting evidence: identify differences in date, geography, method, system
  boundary, or assumptions; report unresolved disagreement fairly.
- Superseded source: explain historical relevance and use current authority for
  present-tense requirements.
- Legal/regulatory statement: separate the source's wording, an author's
  interpretation, and this report's analysis. Cite the controlling primary
  authority when claiming a requirement.

## Repository-specific caution

The [ESIG guide](../../../mds/guides/26-ESIG-FERC-1920-Modeling-Practice-Guide-2026b.md)
is a reference transcription with extraction artifacts. Check its
[PDF](../../../refs/guides/26-ESIG-FERC-1920-Modeling-Practice-Guide-2026b.pdf)
for exact locators and quantitative content. Do not equate its recommendations
with FERC requirements.

## Gate

Every consequential factual/numerical claim has verified support or a visible
limitation. All cited sources exist and support the cited proposition. The
handoff identifies remaining blockers rather than hiding them.
