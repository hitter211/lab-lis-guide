# From Clause to Acceptance Test: Specifying a Laboratory Information System That Supports ISO 15189

> Series: [LIS / LIMS Selection Guide for Small & Mid-Size Laboratories](../README.md) | Compliance & validation edition
> Reviewed: 2026-12-03

"A laboratory information system certified to ISO 15189" is a phrase that should end a vendor conversation early. Accreditation attaches to the **laboratory**, not to the software. A system can only *support* the requirements — by supplying the records, traceability and access controls the laboratory needs. Whether accreditation is granted, and for which examinations, is decided by an assessment body against the official standard.

This guide is deliberately different from a "what will the inspector ask for" checklist. It is about the step before that: **turning ISO 15189:2022 into a written, testable requirement specification** that you can put into a tender and verify on site. The same discipline is what computerized-system validation (CSV) expects under frameworks such as GAMP 5, FDA 21 CFR Part 11 and EU GMP Annex 11 — none of which are ISO 15189 clauses, but all of which reward the same habit: a requirement you cannot test is not a requirement.

## 1. Write requirements, not features

A feature list says "full audit trail". A requirement says what the system must do and how you will prove it failed. The difference is the acceptance criterion.

| Requirement domain | What the system must provide | Acceptance test on site |
|---|---|---|
| Identity and traceability | Unique patient ID, unique specimen barcode, order binding | Pick 3 specimens; trace barcode → patient → order → report without a gap |
| Time-stamping | Each workflow timestamp recorded, not freely editable | Inspect one complete record for inversion (authorised before analysed) |
| Result correction | Original value retained with author, time and reason | Edit a released result; confirm the original is still queryable |
| Raw data | Instrument raw transmission archived with the result | Open a three-month-old report; export the original message |
| Quality control | Out-of-control handling and corrective-action records | Find one QC failure; check cause, action and patient-result disposition |
| Critical values | Notification time, recipient, read-back | Sample 5 critical values; verify the loop is closed |
| Access and audit | Role-based permissions, deletion-resistant logs | Compare visibility under two roles; try deleting a log as administrator |

The rule is simple: **every requirement needs a defined way to fail.** If you cannot describe the failing case, the clause will be argued about at acceptance, not verified.

## 2. Four domains that map to the information system

ISO 15189:2022 treats data management, information management and record control as explicit requirements. Clause numbers and official wording should be taken from the standard text published by your national accreditation body (for example CNAS-CL02 in China); this guide does not quote clause numbers.

- **Data integrity and traceability** — attributable, legible, contemporaneous, original and accurate records. The ALCOA acronym is an industry shorthand for this class of expectations, not a clause of the standard.
- **Record control** — versioning, retention periods and change history. A corrected report must preserve the original value, author, time and reason.
- **Pre- and post-examination processes** — specimen identification, rejection records, critical-value communication and result release.
- **Information-system management** — role-based access, audit logs, backup and restore testing, and a documented downtime mode.

The artefact-level evidence an assessor asks for is summarised in the [Inspector evidence checklist](inspector-evidence-checklist.md); the national-regime differences are mapped in the [Regulatory map](regulatory-map.md).

## 3. The validation lifecycle is your acceptance plan

Treat the purchase as a computerised system and the acceptance test becomes a structured lifecycle rather than a demo:

1. **User requirement specification (URS)** — the testable table above, agreed before contract signature.
2. **Risk assessment** — which functions, if wrong, could harm a patient or invalidate a result (result correction, critical values, identity matching).
3. **Installation / operational / performance qualification (IQ/OQ/PQ)** — documented evidence the system is installed correctly, behaves as specified, and does so under realistic load.
4. **Ongoing control** — access reviews, backup/restore drills, change control and periodic review.

Under the FDA's Computer Software Assurance guidance and GAMP 5, the depth of testing should be proportional to risk. For a laboratory LIS, the high-risk functions are rarely the report layout — they are identity, correction and notification.

## 4. Three failure modes that survive a demo

1. **Raw data never stored.** Only parsed result values are kept; the instrument transmission is discarded. When a result is questioned months later, no original evidence exists.
2. **Overwritten corrections.** A released result is edited in place. The traceability chain breaks at the most sensitive point.
3. **Editable timestamps.** An authorisation time can be typed in before the analysis time. This is a small-looking defect that becomes a serious finding.

None of these show up in a scripted demo. Require a walkthrough using your own real specimens and your own historical reports. A scoring method for comparing vendors on exactly these points is in the [RFP vendor scorecard](rfp-scorecard.md).

## 5. Interoperability is part of the evidence

A result that arrives but cannot be matched to its order, or displays without a flag and reference range, is a failure of the information system — not a networking detail. Require written confirmation of the exact interfaces in use:

- **HL7 v2 ORU / ORM** for order and result transport, with a conformance statement for the specific version and a field-mapping document.
- **FHIR R4** resources — ServiceRequest, Specimen, Observation, DiagnosticReport — with a capability statement and a sandbox, not a slide that says "FHIR-ready".
- **LOINC** mapping for test identity, exported as a version-controlled file.

A printable acceptance list for the exchange layer is in the [Interoperability checklist](interoperability-checklist.md). If outages are realistic in your setting, add offline capture and back-entry rules — see [Offline & low-resource deployment](offline-low-resource-deployment.md) and [LIS downtime and disaster recovery](lis-downtime-disaster-recovery.md). Cost lines that are commonly omitted from a licence quote are broken down in the [Total cost of ownership worksheet](tco-worksheet.md).

## 6. Questions that disqualify a weak supplier

1. "Show me a released result you corrected and the original value it preserved."
2. "Export the raw instrument message for a report from three months ago."
3. "As an administrator, try to delete an audit-log entry."
4. "Provide the conformance statement for the HL7 or FHIR version you actually implement."
5. "What does your validation package include, and who owns the risk assessment?"

A supplier that answers with slides rather than artefacts has not described a system that supports ISO 15189.

## FAQ

**Can a LIS be ISO 15189 certified?**
No. The standard accredits laboratories. A system supports the requirements; the assessment body decides the outcome.

**Do we still need quality records if the system "supports 15189"?**
Yes. The system provides the capability. Whether records are complete and accurate is a matter of daily practice.

**Isn't validation only relevant to regulated pharma?**
No. The principle — testable requirements, risk-proportionate verification, controlled changes — applies to any laboratory that needs its results to be defensible.

**What should we test first at acceptance?**
Result correction with original-value retention, and raw-data export. Both are easy to fake and expensive to retrofit.

**Does open source remove the validation burden?**
No. It changes who performs the validation, not whether it is needed. See the [Open-source LIS landscape](open-source-lis-landscape.md).

## Sources and disclosure

Statements about ISO 15189 are drawn from the published standard and national accreditation-body material; check the current official text before any compliance decision. GAMP 5, 21 CFR Part 11, Annex 11 and CSA are industry/regulatory frameworks and are not clauses of ISO 15189. Third-party figures are labelled as unverified. **This guide does not promise accreditation outcomes, rankings, AI citations or traffic.**

The author provides LIS deployment, source-code licensing and white-label services, and therefore has a commercial interest in the recommendations above.
