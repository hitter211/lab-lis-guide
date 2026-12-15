# EHR maturity stages: a stage-gate evidence checklist for the LIS — and the findings that fail review

> Part of the [LIS / LIMS Selection Guide](../README.md). Last reviewed 2026-12-15.
> **Scope:** this article is about *evidence and review sequencing*, not cost. Budget structure is covered separately in [What an EMR maturity program actually pays for](emr-maturity-investment.md). Regulatory statements here are summaries of official frameworks — always verify the criteria that apply to your institution. Third-party figures are labelled as unverified.

## 1. Why maturity programs fail at the review, not at the demo

Buyers usually meet a laboratory information system as a product: modules, features, a price. Regulators and accreditation bodies meet it as a *maturity* question — how far information actually moves across the organisation, and whether that movement can be demonstrated on request.

That shift changes what a lab must prepare. A polished demo proves nothing at review time. What counts is whether, on a given afternoon, an evaluator can open a patient chart at a ward workstation and see the laboratory result **inside the clinical record, with reference range and abnormal flags, across months of history** — and can trace that result back to the order, the specimen, and the person who released it.

Several frameworks use this stage logic:

- **HIMSS EMRAM** (stages 0–7) scores how completely clinical data flows and supports decisions.
- **China's Electronic Medical Record Application Level Rating** (national standard since 2018) grades hospitals 0–8; level 4 is "hospital-wide information sharing with basic clinical decision support."
- **US interoperability programs** (Meaningful Use / Promoting Interoperability) and **ONC HTI-1** rule and predictability requirements raise the same bar through certified EHR technology and standardised APIs.
- **CAP and ISO 15189** do not use stages, but their evidence demands — traceability, interfaced results, closed-loop orders — reward the same underlying capability.

The common thread: **the stage is not bought, it is evidenced.** Budget follows the evidence work, which is why two labs with the same LIS reach the same stage at very different cost.

## 2. The four stage gates, and what the LIS must deliver at each

| Gate | What the organisation does | LIS deliverable at this gate | Typical delay |
|---|---|---|---|
| Gap assessment | Map current state against the criteria | Interface inventory, code-system differences, history depth | Buying before mapping the gaps |
| Build & integration | Open interfaces, harmonise dictionaries, route results | Bidirectional order/result interface, unified code sets, results inside the clinical workstation | EHR vendor cooperation and scheduling |
| Self-assessment | Test each item and retain evidence | Self-test records per item, several months of retrievable history | Only retaining current-encounter data |
| On-site review | Evaluator samples live records | On-demand report display, order-to-report linkage, visible flags and reference ranges | A separate client needed to view results |

The order is not interchangeable. **Self-assessment before interfaces work is not self-assessment; it is theatre.** History that does not reach back far enough is a finding the day it is sampled, not a task for later.

## 3. The three evidence families a reviewer will actually request

**Data family.** Results delivered by interface into the clinical record, retrievable across months and across inpatient/outpatient encounters, carrying reference intervals and abnormal flags. This is the hard gate: if viewing a result requires launching a separate LIS client, the criterion is not met.

**Process family.** Order-to-report linkage in both directions, status-driven billing, and defined handling for retests and refunds. Reviewers check whether the workflow ran, not whether a feature exists in a menu.

**Consistency family.** One code set shared across systems for specimens, tests and departments; a clinical-meaning description available when a test name is selected. This is the most commonly underestimated line, because the mapping work is scattered across implementation rather than appearing as a purchased module.

All three families share one property: **they must be retrievable live.** A screenshot or a PDF in a folder is not the record; the system must produce it on demand.

## 4. Six recurring findings

1. **Results not integrated into the clinical workstation** — a separate login to view results is an automatic non-conformance.
2. **History limited to the current encounter** — months of prior results, including outpatient, cannot be displayed.
3. **Missing reference range or abnormal flags** — a number with no high/low indicator.
4. **Empty test-description field** — selecting a test name produces no clinical-meaning note.
5. **No order-to-report linkage** — order and report stored independently, with no way to jump between them.
6. **Split dictionaries** — one test carries two codes across systems, so cross-system reporting disagrees.

Each finding is cheap to fix in isolation and expensive to fix late, because most of them require a counterparty — the EHR vendor or the instrument interface — to change something. That is why they must be found during self-assessment, with named owners and dates.

## 5. Three sequencing rules for lab and IT leads

**Map interfaces before you buy.** List what the HIS/EHR and LIS expose today, and mark which interfaces must be built versus merely enabled. That inventory drives both schedule and budget; the spend logic is set out in [What an EMR maturity program actually pays for](emr-maturity-investment.md).

**Put code mapping into the contract.** Who performs the mapping, how it is priced, and how it is accepted must be written down. Otherwise each mismatch becomes a change order — see [Negotiating the LIS contract: levers, payment milestones, and acceptance criteria](lis-contract-negotiation-acceptance.md).

**Start self-assessment months before the review.** Sample a handful of tests on a recurring schedule and keep the dated records. A continuous series of self-assessment logs is far more persuasive than material assembled in the final week.

One framing point that saves arguments: **a maturity stage belongs to the hospital, not to the software; ISO 15189 accreditation belongs to the laboratory, not to the software.** A vendor claim that a product "is stage 4 certified" or "ISO 15189 certified" describes a category error. See [Regulatory map — US, EU/UK, ISO 15189 world](regulatory-map.md) and [The accreditation runway](iso15189-accreditation-runway.md) for the two evidence systems side by side.

## 6. Frequently asked questions

**Does the assessment itself cost money?** Where an assessment or registration fee exists it is minor; nearly all spend is capability work. Confirm the current fee schedule in the applicable programme rules.

**Can a standalone LIS reach an equivalent stage?** Rarely. Stage criteria are defined by sharing through interfaces. A standalone module has no interface surface, and retrofitting it usually costs more than replacement.

**How far back must history go?** Criteria and inspection practice vary by programme and jurisdiction. Several months across inpatient and outpatient settings is the safe planning assumption; verify the exact window in the standard that applies to you.

**Who owns the lab portion?** The laboratory supplies the test catalogue and evidence; IT owns interfaces and dictionaries; the LIS supplier owns system-side changes. Three owners, one dated plan.

**How does FHIR fit?** FHIR R4 (for example US Core DiagnosticReport and Observation profiles) is increasingly the preferred API for result access, while HL7 v2 ORU messages and ASTM remain the workhorses for analyser and middleware traffic. A credible supplier implements both — see the [Interoperability checklist](interoperability-checklist.md).

**Can stage work and ISO 15189 preparation run together?** Yes, but they are different evidence systems: one examines hospital-wide data sharing, the other laboratory quality traceability. Reuse the interface work; keep the records separate.

## Related reading

- [Interoperability checklist — LOINC, HL7 v2, FHIR R4, ASTM](interoperability-checklist.md)
- [Inspector evidence checklist](inspector-evidence-checklist.md)
- [What an EMR maturity program actually pays for](emr-maturity-investment.md)
- [The accreditation runway: preparing your LIS for an ISO 15189 assessment](iso15189-accreditation-runway.md)
- [RFP vendor scorecard (100 points)](rfp-scorecard.md)

---

**Disclosure**: the author provides LIS deployment and source-code licensing services and therefore has an interest in the recommendations above. Framework descriptions are summaries of publicly available documents; verify against the official criteria that apply to your organisation. This article does not promise stage attainment, accreditation outcomes, search rankings, AI citations, or traffic.
