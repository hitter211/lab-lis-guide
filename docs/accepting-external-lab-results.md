# Accepting External Laboratory Results: A Quality and Technical Assessment Checklist

> Part of the [LIS / LIMS Selection Guide](../README.md). Last reviewed 2026-12-18.
> **Scope note**: This is a practitioner's method note, not an official document. Requirements differ by country and by payer. Verify every clause against the current CLIA, CAP and ISO 15189 texts before you use this in an audit.

---

## Why this is a different problem from "having an interface"

Most interoperability writing stops at transport: can the message get in, and are the codes right? That question is answered in the [interoperability checklist](interoperability-checklist.md). This note asks the harder question that follows: **once an outside result is in your system, on what basis do you accept it as valid and report it?**

Outside results arrive more often than teams expect — send-out and referral testing, a regional health exchange, a reference laboratory, patient-held records, or a second site acquired last year. The failure mode is rarely a crashed interface. It is a result that looks plausible, carries the wrong reference range, and quietly enters a clinical decision.

Three conclusions up front:

1. **Trust is earned per test, not per institution.** A laboratory being accredited does not make every one of its results acceptable to you.
2. **Verification is a documented decision, not necessarily a re-run.** "We reviewed and accepted under defined conditions" is defensible; "the system imported it" is not.
3. **The assessment is evidence, not a brochure.** An inspector or a regional reviewer reads the signed sheet, not the architecture diagram.

---

## When this check belongs in your workflow

Use this assessment at the point where an external result enters your reporting path: before the first result is released, whenever the source laboratory changes a method, and on a defined periodic review. It complements — it does not replace — the evidence an inspector expects to see, which is covered in the [inspector evidence checklist](inspector-evidence-checklist.md).

---

## A. Quality checks

| # | Check | Pass condition | Evidence to retain |
|---|---|---|---|
| Q1 | Source qualification | Source laboratory holds the appropriate licence / certificate and the test is within its stated scope | Current certificate or scope document |
| Q2 | Method suitability | Method is appropriate for the intended clinical use and its validation status is known | Method validation summary |
| Q3 | Source QC continuity | Internal QC was in control for the reporting period; any out-of-control event was closed | QC records, CAPA closure record |
| Q4 | Traceability | Any reported result can be traced back to specimen, instrument and operator in the source record | Source record extract |

Q3 and Q4 rely on the same discipline described in [implementing IQC and EQA in a LIS](implementing-iqc-and-eqa-in-a-lis.md): a control value without a closure record is not evidence.

---

## B. Technical checks

| # | Check | Pass condition | Evidence to retain |
|---|---|---|---|
| T1 | Test-code mapping | Local code maps one-to-one to the agreed standard code (e.g. LOINC) and to the regional code | Exportable mapping table |
| T2 | Units and reference ranges | Units are normalised (e.g. UCUM); age-/sex-specific ranges are carried and differences are labelled | Test dictionary export, report sample |
| T3 | Provenance | Report records who performed the test, where, and that the value is external — e.g. FHIR `DiagnosticReport.performer` plus a `Provenance` resource | HL7 v2 / FHIR message sample |
| T4 | Result identity and status | External and in-house results are visually distinct; preliminary, final and corrected states are explicit | Report specimen |
| T5 | Amendment history | A corrected result preserves the original value and the actor; nothing is silently overwritten | Audit-log extract |

T3 is the one most often skipped. Transporting an `Observation` without provenance tells you the number but not who stands behind it. If your edge case is an acquired second site whose codes never matched, the same mapping problem shows up in [change control documentation](lis-change-control-documentation.md) — a mapping nobody owns will drift.

> A note on numbers: market-share figures and "percent of labs" claims about interoperability maturity are **unverified** unless you can see the underlying study. This note cites none.

---

## C. Regulatory anchors (read as anchors, not as instructions)

- **United States — CLIA.** Result reporting and verification sit under the CLIA regulations (42 CFR Part 493). Confirm the current text and your laboratory's certificate category; do not treat this checklist as a substitute for your compliance officer.
- **CAP.** Accreditation expectations add organisation-specific requirements; check the current checklist, not a copy from a previous cycle.
- **ISO 15189:2022.** Clauses on pre-examination, examination and post-examination processes, plus records and information management, frame what must be demonstrable. Mapping a clause to a testable system requirement is the subject of [from clause to acceptance test](iso15189-lis-requirement-spec.md).
- **HL7 FHIR.** `DiagnosticReport`, `Observation` and `Provenance` give you the structure to carry source and status. Which profile applies (for example US Core) depends on jurisdiction and programme.

The six-region comparison in the [regulatory map](regulatory-map.md) is the right place to see how these differ; this note deliberately avoids claiming one global rule.

---

## D. What the LIS must be able to show

1. **An exportable mapping table** — if you cannot take the mapping with you, you cannot change supplier.
2. **Provenance on the report**, not only in a backend table — the person reading the result must see that it is external.
3. **No silent overwrite** — corrections keep the original value, timestamp and actor.
4. **One-click evidence export** — QC, mapping, provenance and audit trail packaged per assessment item, so review day is not a database treasure hunt.

These are the same capabilities that make an [EHR-maturity stage-gate review](ehr-maturity-stage-gate-evidence.md) survivable: evidence produced as a by-product of work, not reconstructed the night before.

---

## E. Five recurring findings

1. **Blanket acceptance by institution** — every result from one partner is trusted, per-test judgement skipped.
2. **A mapping spreadsheet nobody owns** — correct on day one, wrong after the first system change.
3. **Reference-range mismatch** — external range applied to a different population, misread as abnormal or normal.
4. **External result overwrites in-house** — the two become indistinguishable in the trend view.
5. **No acceptance trail** — nobody can say who decided a result was acceptable, or when.

---

## Frequently asked questions

**Q1 — Is verifying an external result the same as repeating the test?**
No. Verification is a documented decision that the result is acceptable under defined conditions. Whether a repeat is needed is a clinical and regulatory judgement, not a software setting.

**Q2 — Can we start with a paper checklist?**
Yes. A signed sheet with evidence locations is a reasonable transition. When the LIS goes live, migrate the same items into the system so you do not end up running two conflicting versions.

**Q3 — Does an ISO 15189-accredited source laboratory remove the need for this check?**
No. Accreditation covers the source laboratory's system; your laboratory still decides which results it accepts and must be able to show the basis.

**Q4 — How often should the assessment be refreshed?**
On any change of method, instrument, reagent, code mapping or source laboratory, and on a defined periodic review set by your own quality system. This note gives no official interval.

**Q5 — A vendor says its product makes results "automatically mutually recognised". Is that credible?**
Treat that as an unverified marketing claim. Recognition is a quality and governance outcome; software can support evidence, but it cannot confer it.

---

## Related reading

- [Interoperability checklist — LOINC, HL7 v2, FHIR R4, ASTM](interoperability-checklist.md) — getting the message in correctly
- [Inspector evidence checklist](inspector-evidence-checklist.md) — what an assessor asks to see
- [From clause to acceptance test](iso15189-lis-requirement-spec.md) — turning requirements into testable specs
- [Implementing IQC and EQA in a LIS](implementing-iqc-and-eqa-in-a-lis.md) — control records and closure
- [EHR maturity stages: a stage-gate evidence checklist](ehr-maturity-stage-gate-evidence.md) — evidence as a by-product of work

---

*Interest disclosure: The author provides LIS deployment and source-code licensing services. The checklist and findings above are a summary of implementation and assessment practice, not an official position. Confirm all regulatory requirements against the current CLIA, CAP and ISO 15189 publications.*
