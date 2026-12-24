# Writing patterns observed in local references

These notes summarize rhetorical and presentation choices, not source prose.
Page numbers below are PDF page positions, not necessarily journal page numbers.
The references are optimization-software papers with different article types;
they are examples, not universal journal requirements or current API guidance.

## Source observations and reusable patterns

| Source and inspected location | Observation | Pattern to reuse |
| --- | --- | --- |
| [Diamond and Boyd, CVXPY (2016)](../../../../refs/16-cvxpy%20-%20A%20Python-Embedded%20Modeling%20Language%20for%20convex%20opt.pdf), PDF p. 1, Abstract and Introduction | Defines the tool and problem class immediately, explains the translation burden, then positions the contribution against related modeling tools | Start with purpose, practical need, and specific contribution rather than generic importance |
| Same source, PDF p. 2, Sections 2 and 3 | Introduces a compact least-squares example with data dimensions; distinguishes the modeling interface, canonicalization, and solvers | Connect mathematical notation to a small example and explain boundaries between components |
| [Dunning, Huchette, and Lubin, JuMP (2017)](../../../../refs/17-JUMP-%20A%20Modeling%20Language%20for%20math%20modeling.pdf), PDF pp. 1-2, Abstract and Introduction | Establishes context and related systems, then motivates implementation, extensibility, and scientific-workflow requirements | Make the gap concrete and connect design goals to users and workflows |
| Same source, PDF p. 9, Section 4.1, Benchmarks | Defines a measured modeling interval and specifies solver and modeling-system versions | Define exactly what a benchmark measures before claiming comparative performance |
| [Lubin et al., JuMP 1.0 (2023)](../../../../refs/23-JUMP-%20recent%20improvementstoamodelinglanguagefor.pdf), PDF pp. 1-2, Abstract, Introduction, and Section 2 | Bounds the update by releases, distinguishes user-visible changes from lower-level interface work, gives a section roadmap and syntax example | For an update paper, state the reference version, change scope, and relevance to the reader |
| [Hofmann, Linopy (2023)](../../../../refs/23-linopy-Linear%20optimization%20with%20n-dimensional.pdf), PDF pp. 1-2, Summary and Statement of need | Uses a software-note structure, compares existing approaches, and connects an array-based representation to capabilities | Choose structure by venue; explain how a design addresses a specific unmet need |
| Same source, PDF p. 2, formulation and Figure 1 | Defines dimensions and coordinates; presents time/memory trends with units, baseline packages, problem family, and a stated overhead definition | Keep notation explicit and attach benchmark interpretation to setup and metric definitions |

## Synthesis for this repository

1. Move from need to gap to contribution. Related work should establish the
   comparison, not decorate a claim of novelty.
2. Explain the mathematical abstraction before its implementation details.
   Keep modeling, solver interaction, and solution computation distinct.
3. Use small examples to establish usability and mechanisms, and experiments
   to establish performance. One cannot substitute for the other.
4. State versions, measured intervals, baseline methods, and problem scales.
   A historical benchmark is not evidence of current comparative performance.
5. Prefer descriptive sections with a clear purpose. Short software notes need
   not mimic the organization of a full experimental article.
6. Use quantified, bounded comparisons and explicit definitions of metrics.
   General writing guidance in the main skill adds uncertainty and robustness
   checks; their inclusion here does not imply every reference used them.
7. Availability information supports a software contribution, but URLs, licenses,
   and artifact versions must be verified for the manuscript being written.

## Boundaries

- Do not adopt historical code snippets, licenses, or performance rankings as
  present-day facts. Verify the actual software revision and documentation.
- Citation and typography differ across these venues. Use the target venue's
  template rather than choosing one reference's formatting arbitrarily.
- These notes do not assess the correctness of every claim in the source papers
  and do not imply inspection of every page or visual detail.
- Revisit a source when a new claim needs additional evidence. PDF text
  extraction can lose layout, symbols, and links; inspect the PDF visually when
  those details matter.
- Never reproduce source paragraphs or reconstruct a paper from these notes.
