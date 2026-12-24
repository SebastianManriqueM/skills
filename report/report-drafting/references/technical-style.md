# Technical report house style

This is an original synthesis for this workspace, not a reproduction of an
external style manual. See the [source notes](../../../REPORT-WRITING-SOURCES.md).

## Priority and audience

Follow explicit client/regulator/publisher requirements first, then the user's
organizational template, then this guide. State consequential deviations.
Do not apply academic conference constraints to an engineering memo by default.

Use formal, plain, objective English. Prefer direct verbs and active voice when
the actor matters. Passive voice is appropriate when the actor is irrelevant or
the required report convention calls for it. Use past tense for completed work,
present tense for established facts and what a displayed result shows, and
conditional/future tense for proposals and forecasts.

## Structure and prose

- Put the decision-relevant finding early; write the summary after the body.
- Use informative headings, not generic headings that hide the subject.
- Keep each paragraph focused on one idea and lead with its point.
- Prefer concrete, specific statements over abstractions and promotional claims.
- Remove repetition, throat-clearing, empty intensifiers, and unsupported words
  such as "clearly," "optimal," "robust," or "significant."
- Define acronyms on first use in the body and separately in a standalone
  summary. Keep terms consistent; do not rotate synonyms for technical concepts.
- Use numbered lists for sequences and bullets for non-sequential items. Keep
  list items parallel in grammar.
- Use descriptive links and cross-references. Explain specialized terminology
  at the audience's level without diluting technical precision.
- Do not impose a universal sentence-length threshold; split sentences when
  structure obscures a condition, actor, comparison, or conclusion.

## Argument and uncertainty

Distinguish what the source says, what the project found, what was calculated,
what is assumed, and what the author recommends. State the comparison baseline,
system boundary, conditions, and uncertainty alongside important results.

Correlation is not causation. A scenario is not a forecast by default. An
unvalidated model output is not an observed outcome. Absence of evidence is not
evidence of absence. Explain what limitations mean for the reader's decision.

Recommendations should specify the action, rationale, trade-off, dependencies,
and next verification step. Name an owner or deadline only when supplied.

## Numbers and units

- Use numerals for technical quantities, a leading zero below one, consistent
  significant figures, and units in text, table headers, and axes.
- Use a space between a number and an SI unit symbol: `230 kV`, `15 MW`,
  `30 MWh`. Unit symbols are case-sensitive and do not take plural endings.
- Define energy/risk metrics and their units explicitly. Do not conflate MW
  with MWh, or expected unserved energy with loss-of-load probability.
- Write ranges unambiguously, for example `10 MW to 20 MW`. Define the denominator
  for rates and distinguish percentage changes from percentage-point changes.
- For SI-oriented scientific content, use NIST conventions, including `5 %`.
  If a client/business style requires `5%`, apply that consistently and record
  the exception. Do not silently mix the two.
- Follow the client's digit-grouping convention. Without one, use decimal
  points and avoid grouping four-digit technical values; explain large values
  with units/scaling rather than ambiguous separators.
- For money, state currency and price year, real or nominal basis, and discounting
  where applicable. A monetary number without its basis is incomplete.
- Do not increase precision beyond the data or round before aggregation.

## Layout and accessibility

Use real headings, simple readable tables, sufficient white space, legible
fonts, and consistent captions. Put visual evidence near its discussion.
Preserve meaningful distinctions in grayscale and supply alt text.

Do not shrink fonts or margins to hide a page-limit failure. Shorten or move
nonessential detail while preserving methods, evidence, and material caveats.
Keep detailed reproducibility information in appendices when appropriate.

## Example of scoped language

Weak: "The new model proves the project is the best option."

Better pattern: "Under the stated baseline and scenario assumptions, the
analysis favors this option on the evaluated criteria. The ranking remains
conditional on the unresolved inputs described in the limitations section."

This is a wording pattern, not a claim about any study in the workspace.
