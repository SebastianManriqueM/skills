---
name: nerc-reliability-standards
description: "NERC reliability standards quick reference for power-systems methodology authors. Use when writing or reviewing a methodology document (math.md, user_guide.md, plan.md) involving TPL-001-5.1 (planning contingency categories P0—P7), FAC-011-4 (SOL methodology), FAC-014-3 (establishing and communicating SOLs), TOP-001-6 (real-time operations), or MOD-030-3 BC (flowgate methodology). Use the official index to verify version, status, applicability, and clauses."
user-invocable: true
---

# NERC Reliability Standards — Methodology Reference

Quick reference for citing and applying NERC reliability standards when
authoring power-systems methodology documents (math, planning, PRD, user
guide). Use the [official NERC Reliability Standards index](https://www.nerc.com/standards/reliability-standards)
to locate the relevant standard, and confirm the applicable revision, effective
date, jurisdiction, and status before citing. Historical or jurisdictional
references are not evidence of a current, generally applicable requirement.

## When to Use

Load when the task involves any of:

- Motivating a contingency-analysis method (N-1, N-1-1, common-mode) from a
  specific NERC clause.
- Defining or distinguishing **SOL**, **IROL**, **Facility Rating**,
  **Flowgate**, **Transfer Capability**.
- Mapping NERC contingency categories **P0 — P7** to a PCM / UC formulation.
- Writing the *References* section of a `math.md` or `user_guide.md`.
- Reviewing whether a claim ("this enforces N-1") is supported by the
  cited clause.

## Standards Covered

| Standard | Scope (one-line) |
|----------|------------------|
| **TPL-001-5.1** | Transmission planning performance requirements. Defines contingency categories P0 — P7 and required system performance for each. |
| **FAC-011-4** | SOL methodology: how a Reliability Coordinator establishes the methodology used to compute SOLs and IROLs. |
| **FAC-014-3** | Establishing and communicating SOLs / IROLs derived from the FAC-011 methodology. |
| **TOP-001-6** | Real-time operations: actions a Transmission Operator must take to prevent or mitigate instability and SOL/IROL exceedances. |
| **MOD-030-3 BC** | Flowgate methodology (Available Transfer Capability — Flowgate Methodology). Verify jurisdiction and status before applying. |

## Key Terms (working summaries, not authoritative definitions)

- **SOL — System Operating Limit**: the value of any system condition that
  satisfies the most-limiting of the prescribed pre- and post-contingency
  operating criteria. See FAC-011-4.
- **IROL — Interconnection Reliability Operating Limit**: an SOL whose
  violation could lead to instability, uncontrolled separation, or
  cascading. See FAC-011-4 / TOP-001-6.
- **Facility Rating**: the maximum or minimum value the equipment can sustain
  without violating applicable equipment limits (continuous = Rate A,
  short-term = Rate B / LTE, momentary = Rate C / STE).
- **Flowgate**: a portfolio of transmission facilities monitored as an
  aggregate constraint (MOD-030).
- **Contingency**: an unexpected failure or outage of a system component.

## Contingency Categories (TPL-001-5.1, Table 1)

Cite these by letter + number when motivating a contingency study:

| Category | Description | Initial Condition |
|----------|-------------|-------------------|
| **P0** | No contingency | System intact |
| **P1** | Single contingency (loss of one element) | System intact |
| **P2** | Single contingency (bus, internal breaker fault) | System intact |
| **P3** | Multiple contingencies (loss of generator, then system adjusted, then NERC contingency) | Loss of generator |
| **P4** | Multiple contingencies (fault + stuck breaker) | System intact |
| **P5** | Multiple contingencies (delayed fault clearing) | System intact |
| **P6** | Multiple contingencies (two overlapping events) | Loss of one element + system adjusted |
| **P7** | Multiple contingencies (common-structure / common right-of-way) | System intact |

Generic N-1 and N-1-1 screening can model cases resembling **P1** and **P6**,
respectively. Verify the actual event sequence, allowed adjustments, and
performance criteria before claiming category coverage.

## Citation Convention

Cite NERC standards in methodology docs as:

> NERC TPL-001-5.1, Table 1, Category P1.
> NERC FAC-011-4, R1.
> NERC TOP-001-6, R13.

In a *References* section at the end of `math.md` / `user_guide.md`, link to
the verified official document for the applicable version.

Example block to copy:

```markdown
## References

* NERC TPL-001-5.1, *System Planning Performance Requirements*, Table 1.
* NERC FAC-011-4, *System Operating Limits Methodology*, R1 — R4.
* NERC FAC-014-3, *Establish and Communicate System Operating Limits*.
* NERC TOP-001-6, *Transmission Operations*, R13 — R14.
* NERC MOD-030-3 BC, *Flowgate Methodology* (Available Transfer Capability).
```

## Clause → Sienna Mapping (working dictionary)

Treat these as candidate modeling correspondences, not verified API contracts
or evidence of compliance. Check package versions, units, and the actual
equipment rating data. A study-specific mapping belongs in its methodology.

| NERC clause | Method symbol / object | Sienna mapping |
|-------------|------------------------|----------------|
| TPL-001-5.1, P1 | $L_{ij}$ (single-element pre-contingency limit) | `TransmissionInterface` + `ConstantMaxInterfaceFlow` |
| FAC-011-4, R1 (SOL methodology) | $S_{km}^{rated}$ — Facility Rating bound | `PSY.get_rating(branch)` / Rate A |
| FAC-011-4, R1 (SOL methodology — short-term) | Rate B (LTE) | `PSY.get_rating_lte(branch)` (custom field) |
| MOD-030-3, Attachment 2 | Flowgate | `TransmissionInterface` (multi-branch) |

## Rules When Writing Methodology Docs

1. **Always cite a clause**, never just the standard name. "NERC TPL-001"
   alone is ambiguous; use "NERC TPL-001-5.1, R2.4.1".
2. **Verify definitions** in the applicable standard or NERC Glossary;
   distinguish exact definitions from explanatory summaries.
3. **Use P-categories** (P0 — P7) when classifying the contingency set the
   method covers.
4. **Distinguish planning vs operations**: TPL (planning) ≠ TOP (real-time).
   A PCM method that runs day-ahead should cite TPL for the contingency
   list and TOP for the post-event action requirements only when those
   actions are modeled.
5. **Do not invent clause numbers.** If you are unsure, open the PDF and
   verify before citing.

## Anti-patterns

- Citing "NERC standards" without identifying the standard.
- Calling every transmission limit an "SOL" — Rate A is a Facility Rating,
  not an SOL.
- Mixing P1 (N-1) with P6 (N-1-1) when the implementation only handles
  single-element outages.
- Forgetting that **Flowgate** (MOD-030) and **Transmission Interface**
  (Sienna) are not the same concept by definition; document the equivalence
  you assume.
