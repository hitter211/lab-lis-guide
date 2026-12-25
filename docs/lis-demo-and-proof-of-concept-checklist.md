# Running a laboratory information system demo that actually tests something: a buyer's proof-of-concept checklist

> Series: [LIS / LIMS selection and go-live guide](../README.md) — evaluation and verification
> Updated: 2026-12-25
> This guide covers one narrow question: how to structure a vendor demonstration or free trial so it produces evidence rather than impressions. Scoring weights live in the [RFP and vendor scorecard](rfp-scorecard.md); writing a vendor-neutral specification is covered in [Writing a vendor-neutral LIS tender specification](vendor-neutral-lis-tender-specification.md); validation ownership after contract signature is in [On-premise LIS deployment validation](on-premise-lis-deployment-validation.md). None of those is repeated here.

---

## 1. The short version

1. **A demonstration is a sales artefact, not a verification record.** Under CLIA, CAP and ISO 15189:2022, the laboratory owns verification of the system it actually uses; a vendor's scripted demo does not transfer that obligation.
2. **Free usually means the demonstration environment and standard software, not interface engineering, data migration or on-site implementation.** Ask for the boundary in writing before the first call.
3. **Run the demo against your own test menu, your own workflow script and your own analyser list.** If the vendor needs its own clean dataset to look competent, that is a finding, not a convenience.

## 2. What "free demo" and "free trial" usually cover

| Typically included | Typically excluded or separately priced |
|---|---|
| Time-limited demonstration environment | Bidirectional HL7 v2 or FHIR interface to your EHR |
| Sample test catalogue and demonstration data | Analyser-specific driver development and wiring |
| Remote walkthrough and basic user training | Historical result migration and dictionary clean-up |
| Standard report templates | On-site implementation, custom forms and workflows |
| Screen-sharing or a sandbox account | Security assessment remediation and validation documentation support |

**Non-negotiable boundary:** never enter real patient names, medical record numbers or clinical results into a vendor demo environment. Use de-identified data, and put the retention period and deletion method in writing. In the United States, PHI handled in a vendor environment brings HIPAA Business Associate considerations; in the EU and UK, personal data handling brings GDPR or UK GDPR obligations. Confirm with your own compliance officer rather than assuming a demo is exempt.

## 3. Three reasons a demo is not validation

| Framework | What the laboratory must be able to show | What a demo cannot prove on its own |
|---|---|---|
| CLIA (42 CFR Part 493) | That the laboratory's own methods, equipment and reporting process meet applicable requirements, with records available for inspection | That a vendor's sample database behaves like your instruments and your staff |
| CAP accreditation | Documented verification before first patient use, ongoing quality monitoring and competency records | That a scripted walkthrough satisfies inspection expectations |
| ISO 15189:2022 | Traceability across the examination process, control of records, audit trails and defined responsibility for information system functions | That the vendor's configuration matches your quality system |

Where electronic records and signatures are in scope, 21 CFR Part 11 (US) and EU Annex 11 require controls such as unique user identity, tamper-evident audit trails and record retention. A demo that shows a nice report screen but cannot show who changed a released result and why has not tested the part an assessor will ask about. Verify current requirements against the official texts: [eCFR](https://www.ecfr.gov/), [CAP](https://www.cap.org/), [ISO 15189](https://www.iso.org/) and [EMA Annex 11](https://www.ema.europa.eu/).

## 4. Four inputs to prepare before the call

1. **Your own test menu** — 20 to 30 high-volume analytes with units, reference intervals, delta checks and critical-value thresholds.
2. **Three workflow scripts** — outpatient, inpatient and urgent/stat, each written from order entry to result delivery, including who reviews and who releases.
3. **An analyser and interface inventory** — make, model, serial communication versus network, bidirectional capability, plus your current EHR vendor and available interface documentation.
4. **A role and permission matrix** — who enters results, who verifies, who releases, who may amend a released report, and who may export data.

With these four inputs in hand, the session becomes a structured test. Without them, the vendor can only demonstrate the path that was rehearsed.

## 5. A 60-minute scripted demonstration

| Minutes | Ask the vendor to do this | Pass criterion |
|---|---|---|
| 0–10 | Create an order, print a barcode, log specimen receipt | Every step carries a timestamp and user identity |
| 10–25 | Build three analytes from your menu on the fly, enter results, release a report | Units, reference intervals and flags match your definitions |
| 25–35 | Amend an already released report | Original value, reason, user and time are retained, not overwritten |
| 35–45 | Trigger one internal quality control failure | Rule fires or flags, and an out-of-control record can be opened and closed |
| 45–55 | Demonstrate a critical-value notification and result return to the chart | Notification time, recipient and read-back confirmation are visible |
| 55–60 | Show role-based access and export a sample dataset | Permissions differ by role; export is structured and readable |

Do not try to squeeze real analyser wiring or EHR integration into 60 minutes. Those belong in a separate, time-boxed proof of concept with one representative instrument and one test interface channel.

## 6. When to escalate to a proof of concept

Escalate when any of the following is true: you run legacy instruments with unclear protocols; your EHR vendor controls interface changes; your laboratory is preparing for CLIA, CAP or ISO 15189 assessment; or you are migrating historical results. A proof of concept should have a written scope, a named owner on each side, a test channel isolated from production, and a fixed end date. Agree in advance on what is being tested: ASTM or HL7 v2 messaging, FHIR DiagnosticReport and Provenance resources, bidirectional order download, or audit-trail export. For a broader view of interface and deployment obligations, see [Interoperability checklist for cross-border LIS projects](interoperability-checklist.md) and [Inspector evidence checklist](inspector-evidence-checklist.md).

## 7. Exit checklist and POC deliverables

| Check | Pass criterion | Evidence to keep |
|---|---|---|
| Specimen traceability | Receipt, analyser and review steps are traceable | Timestamped screenshots and exported event log |
| Report amendment | Before and after values, reason and user are retained | Amendment history export |
| QC failure | Rules are configurable and closure is recorded | Out-of-control record sample |
| Critical value | Notification and read-back are queryable | Critical-value log export |
| Interface messages | Field mapping and returned results agree | Sample HL7 or ASTM messages |
| Access control | Roles restrict both view and edit | Role matrix and audit log sample |
| Data exit | Structured export with a data dictionary | Export file and field specification |

Close the proof of concept with four artefacts: the completed checklist, sample interface messages, an open-issues list with owner and target date, and written confirmation of how demonstration data will be deleted. Feed the checklist into your [RFP and vendor scorecard](rfp-scorecard.md) so three vendors are compared on the same evidence.

## 8. Five traps that make a trial worthless

- **A spotless demo catalogue** — the vendor's dictionary is maintained; yours is not. Always build at least three items live.
- **Confusing data entry with integration** — manual entry, analyser communication and EHR exchange are three distinct capabilities and must be tested separately.
- **No end date and no data-deletion clause** — a sandbox left running creates both cost and data-custody exposure.
- **Different scripts for different vendors** — without a common checklist, the decision drifts back to whichever salesperson was most likeable.
- **Discussing price only after the trial** — by then you have lost the strongest moment to negotiate scope, interface counts and implementation days.

## FAQ

**Q1: Should we sign a confidentiality agreement before a demo?**
Yes. Even with de-identified data, document confidentiality, the trial period, deletion obligations and a prohibition on reusing your workflows or test menu for other customers.

**Q2: How long should a trial last?**
A scripted functional demonstration needs 60 to 90 minutes. A trial using your own catalogue and workflows usually needs one to two weeks. Instrument and EHR integration require a separately scheduled proof of concept.

**Q3: What if the vendor will only send a recorded video?**
A recording cannot test permissions, audit trails or your workflows. Ask for at least one live remote session where you dictate the test items and the vendor operates the system.

**Q4: Can we connect a real analyser or EHR during a trial?**
Yes, but only on an isolated test channel with de-identified data and a written split of responsibilities for each side's interface work. Never test against production feeds.

**Q5: Does passing a demo or POC mean the laboratory is validated?**
No. A demonstration or POC supports the purchasing decision. Formal verification before first patient use, ongoing quality control and inspection readiness remain the laboratory's responsibility under applicable regulations and accreditation standards.

## Sources and verification status

Regulatory obligations are stated at framework level only. Confirm current text and local applicability with [eCFR (CLIA, 42 CFR Part 493)](https://www.ecfr.gov/), [CAP](https://www.cap.org/), [ISO 15189:2022](https://www.iso.org/), [EMA Annex 11](https://www.ema.europa.eu/) and [FDA 21 CFR Part 11](https://www.ecfr.gov/). No commercial performance figures or third-party ranking numbers are used in this guide.

## Disclosure

The author provides LIS deployment and source-code licensing services and therefore has a commercial interest in the selection approach described here. The checklists are practical experience, not regulatory advice or a compliance guarantee; verify against your own quality system and applicable law.
