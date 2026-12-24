---
name: scientific-writing
description: Analyze research results and write, revise, or review scientific manuscripts, abstracts, methods, results, discussions, and conclusions using evidence-based academic style. Use for scientific papers and optimization or scientific-software research, with conventions grounded in the repository reference papers.
---

# Scientific writing

Produce original, precise, evidence-grounded prose. Venue instructions and the
existing manuscript take precedence over default conventions.

## Workflow

1. Identify the research question, contribution, audience, article type, venue,
   requested section, and constraints. Read relevant manuscript and result files.
2. Audit the evidence using the checklist below. Resolve interpretation-changing
   uncertainties before drafting; mark other missing inputs visibly.
3. Read [reference-derived patterns](references/reference-patterns.md) when
   choosing the narrative and structure. Reopen the cited PDF for literature
   claims or details not established by these notes.
4. Sketch a claim-driven outline and map each claim to a result or source.
5. Draft methods and results first when appropriate, then discussion,
   introduction, conclusion, and abstract. Follow another order if requested.
6. Revise in passes: scientific validity; argument and organization; sentence
   clarity; notation and citations; numerical and submission consistency.
7. Return the requested text or edits, evidence sources, and unresolved issues.

## Analyze results before narrating them

- Identify the data files, producing model/script, revision when available,
  inputs, scenario boundaries, units, and preprocessing. Never overwrite raw data.
- Check duplicates, missing observations, outliers, non-finite values, coordinate
  alignment, infeasible runs, timeouts, and censoring. Explain exclusions and
  their effect; do not silently impute or discard inconvenient observations.
- Separate measured outputs from calculated metrics and interpretations. Document
  formulas, aggregation weights, normalization, and denominators.
- Compare like with like: instances, solver/version, hardware, thread counts,
  tolerances, time limits, stopping rules, data, and implementation settings.
- For optimization experiments, record objective direction, units, feasibility,
  solver termination status, primal/dual bounds and gap when available. A feasible
  incumbent is not necessarily an optimum; an unbounded or infeasible run is not
  a valid objective comparison.
- For performance experiments, separate compilation/warm-up, model creation,
  serialization, solver time, total wall time, and memory. Define the timed
  interval and whether memory is peak, incremental, process-local, or system-wide.
- State sample size and the unit of replication. Do not treat correlated time
  steps or repeat measurements on one instance as independent problem instances.
- For stochastic experiments, state seeds, independent replications, estimator,
  uncertainty measure, and how intervals were obtained. Distinguish standard
  deviation, standard error, and confidence intervals.
- Report effect size and uncertainty when justified; use statistical tests only
  when their assumptions and the design support them. Statistical significance
  is not practical importance, and non-significance is not proof of equivalence.
- A percent change is `100 * (new - baseline) / baseline` for a nonzero baseline;
  identify the denominator and sign convention. For a positive runtime baseline,
  a reduction is `100 * (baseline - new) / baseline`, and speedup is
  `baseline / new` for positive times. Do not average ratios interchangeably with
  ratios of averages or compute relative change against zero without explanation.
- Match displayed precision to measurement quality. Keep full precision during
  calculations and round only for presentation.
- Test robustness across relevant scales, scenarios, and sensitivity settings
  when evidence exists. Limit claims to tested conditions; do not invent studies
  or present an explanatory hypothesis as a demonstrated mechanism.

Use a compact evidence map:

| Claim | Source and location | Calculation/method | Scope or limitation |
| --- | --- | --- | --- |
| Proposed finding | Result file, rows, or figure | Metric and aggregation | Tested cases and uncertainty |

The row above is a template, not evidence. Populate it from actual artifacts.

## General style rules

- Prefer precise nouns and direct verbs. Use familiar disciplinary terminology
  consistently; avoid ornate synonyms, promotional language, and filler.
- Give each paragraph one purpose: topic/claim, evidence or explanation,
  interpretation, and a transition when needed. Do not force all four moves into
  every short paragraph.
- Use active voice when responsibility or method matters. Use passive voice
  when the procedure/object is the focus. First-person plural is acceptable when
  the venue allows it; do not claim multiple authors if authorship is unknown.
- Usually use present tense for established knowledge and what a figure shows,
  past tense for completed procedures and observations, and qualified present
  tense for interpretations. Maintain local consistency rather than a rigid rule.
- Distinguish evidence from inference: "we measured" for observations,
  "suggests" for qualified interpretations, and "may" for hypotheses.
- Replace "better", "efficient", and "scalable" with a metric, comparator, and
  tested range. Avoid "novel", "first", "state of the art", "proves", and
  "significant" unless the exact claim is substantiated.
- Introduce abbreviations at first use; minimize uncommon ones. Define symbols,
  domains, indices, dimensions, and units before or immediately after use.
- Use consistent capitalization, spelling variant, terminology, and notation.
  Do not confuse a modeling language, mathematical formulation, algorithm,
  solver, and software implementation.
- Integrate equations grammatically and explain their role. Present only the
  mathematics needed to reproduce or understand the argument.
- Use neutral, specific related-work comparisons. Cite a source beside the claim
  it supports, not as an undifferentiated cluster at the end of a long paragraph.
- Paraphrase independently; references provide evidence and structural patterns,
  not reusable wording. Never invent citations or copy another paper's narrative.

## Section patterns

Choose the article shape rather than mechanically imposing IMRaD. A software
note may use Summary and Statement of need; a full experimental study typically
needs explicit Methods, Results, and Discussion.

| Section | Required rhetorical moves | Common failure |
| --- | --- | --- |
| Title | Identify subject and distinctive contribution accurately | Unsupported superlatives |
| Abstract | Problem/need, approach, supported main finding, scoped implication | Results absent or invented |
| Introduction | Context, relevant work, specific gap, contribution, scope | Broad survey without a question |
| Related work | Compare approaches on relevant dimensions and locate the gap | Citation list without synthesis |
| Methods/formulation | Inputs, assumptions, notation, procedure, settings, validation | Missing reproducibility details |
| Results | Question, metric/setup, observation, magnitude and uncertainty | Mixing speculation with measurement |
| Discussion | Interpretation, comparison, alternatives, limitations, implications | Universal claims from narrow tests |
| Conclusion | Answer the question, synthesize contributions, bound implications | New evidence or abstract repetition |
| Availability/back matter | Verified artifacts, licenses, funding and required disclosures | Invented links or approvals |

For a software paper, explain the design decision, why it addresses the need,
what behavior it enables, and the evidence or example demonstrating that behavior.
Use a compact example that follows the mathematical formulation. Do not turn the
paper into exhaustive API documentation.

Original drafting scaffolds (replace brackets with verified content):

- Introduction: "[Application] requires [capability]. Existing approaches
  [supported limitation]. We present [contribution] to address [specific gap],
  evaluated under [scope]."
- Results: "Under [matched conditions], [method] achieved [metric and uncertainty]
  compared with [baseline]. The difference was [effect size] over [tested range]."
- Discussion: "This result is consistent with [supported explanation], although
  [alternative or limitation] prevents concluding [stronger claim]."

Scaffolds are reasoning aids, not mandatory wording. Do not leave bracketed
inputs unresolved in a submission-ready manuscript.

## Figures, tables, and citations

- Choose figures for trends, distributions, relationships, or architecture;
  tables for exact values and compact comparisons. Avoid redundant displays.
- Explain the main finding in the text and cite the display by label. Do not
  merely announce that a figure exists or repeat every table entry.
- Captions should identify the quantity, units, cases, panel meanings, sample
  sizes, uncertainty convention, and relevant settings. Distinguish schematic
  illustrations from measured results.
- Use readable fonts, meaningful axis ranges, color-accessible encodings, and
  line styles/markers. Explain logarithmic scales, normalization, and truncation.
- Verify that values agree among text, abstract, tables, and plots.
- Verify source title, authors, year, venue, and identifier before adding a
  bibliography entry. Use current sources for current software behavior;
  historical reference papers do not establish present-day APIs or performance.
- Follow the [LaTeX skill](../latex/SKILL.md) for implementation details.

## Final scientific quality gate

- The question, contribution, and tested scope are explicit.
- Every quantitative/comparative claim maps to a verified source or calculation.
- Methods allow a reader to understand or reproduce the experiment.
- Conclusions match the results; negative results and limitations remain visible.
- Uncertainty, feasibility, denominators, units, and rounding are correct.
- Literature attribution and bibliography metadata have been checked.
- Acronyms and mathematical notation are defined and used consistently.
- Abstract, body, captions, and conclusion tell the same supported story.
- Venue structure, length, required disclosures, and availability requirements
  are satisfied, or their missing inputs are explicitly reported.
- No invented details, unresolved final-draft placeholders, or copied prose remain.
