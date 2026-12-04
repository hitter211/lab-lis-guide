# The Accreditation Runway: Preparing Your Laboratory Information System for an ISO 15189 Assessment

> Part of the [Laboratory Information System guide for small and mid-size hospitals](../README.md). This article describes a phase-by-phase preparation timeline from the LIS side. It is not an official document; accreditation requirements and clause wording belong to the issuing bodies (ISO, CNAS, CAP, CLIA). Assessment outcomes are decided by the assessment team, not by any software.

Most laboratories preparing for an ISO 15189:2022 assessment spend their energy on documents: policies, SOPs, forms, signature pages. Then the assessor arrives and does something deceptively simple — picks one specimen at random and asks you to trace it end to end, on the spot, through your information system.

That is the moment the document binder stops mattering and the **evidence chain** starts mattering. An LIS is not a filing cabinet for accreditation; it is the production line that generates traceable records every single day. A production line cannot be built in the last month before the assessment — it has to be running from the day your quality system goes live.

This article lays out a phase-gate runway, from the decision to seek accreditation to the assessment day itself and the corrective-action period afterwards. The same logic applies whether your reference framework is ISO 15189, a CAP checklist, or CLIA record-keeping requirements: the regulator differs, but the pattern — traceability under sampling — is the same.

## Phase 1 (roughly T-12 to T-9 months): build the system while you build the SOPs

When the quality system is being drafted, the LIS work is not configuration yet — it is **consistency**. Three tasks matter here:

1. **Walk every SOP through the system with real data.** Specimen receipt, rejection, result verification, critical-value notification, result amendment: run each workflow end to end and check that what the SOP says is what the system does. Assessors find the "paper process and digital process disagree" gap faster than anything else.
2. **Freeze the authorisation matrix.** Who may verify results, who may amend them, who may change reference intervals — one table, signed off, and actually implemented in system roles. An authorisation matrix that exists only in Word is a finding waiting to happen.
3. **Clean the dictionaries once, completely.** Test panels, specimen types, ordering departments, clinician lists. Dictionary churn after go-live breaks historical traceability: a report linked to a test code that no longer exists is hard to explain in the room.

## Phase 2 (T-9 to T-6 months): accumulate running records — change nothing

Your application will need quality-system records that cover the whole standard; the exact duration and conditions are defined by the accreditation body's current rules, so verify against their published documents rather than this article. During this window the discipline is **architectural freeze**: no dictionary overhauls, no workflow redesigns, no permission reshuffles. Records must accumulate naturally, because artificial or retro-fitted records show seams that sampling exposes.

Add one weekly habit, ten minutes: pick one random specimen, walk barcode → order → result → report, and confirm the chain is unbroken. A broken chain found in week 12 is an operations fix; the same break found by an assessor is a nonconformity.

## Phase 3 (T-6 to T-3 months): internal audit and management review

The internal audit is your rehearsal, and the LIS has two specific jobs in it:

- **Export by clause, not by screenshot.** When the auditor asks for six months of result-amendment records or critical-value closure evidence, the system should produce them as a filtered export. If your only tool is the print screen key, that is itself a gap worth logging.
- **Land corrective actions in the system, not in memos.** If the audit finds that emergency specimens routinely arrive without clinical information, the fix should be a mandatory field or an interface warning in the LIS — not a memo reminding staff to be careful. Assessors evaluating previous nonconformities look for systemic fixes; a memo guarantees the question "how do you know it will not happen again?"

Management review is easier if system-derived quality indicators (turnaround-time distributions, critical-value completion rates, downtime counts) come straight out of the LIS. Hand-transcribed statistics invite questions about their origin.

## Phase 4 (T-3 to T-1 months): the mock assessment and the cleanup

Run one full mock assessment with your own staff, sampling exactly as an assessor would: random specimen, live trace, live system demonstration. Then spend the last month on hygiene:

- **Purge zombie data.** Test specimens, duplicate patient records, retired dictionary entries. Harmless in daily operations, embarrassing in a sampled trace.
- **Prove one restore.** Assessors commonly ask what happens if the system fails. Answer with a documented backup-restore exercise, not with a promise. (The six records inspectors ask for during downtime are covered in the [downtime and disaster-recovery article](docs/lis-downtime-disaster-recovery.md).)
- **Rehearse the three chains** you will be asked to demonstrate: specimen chain of custody, amendment with audit trail and republished report, and downtime-to-recovery with complete records.

## Assessment day: four rules for the system side

1. **Have a working demo account and terminal** verified before the opening meeting. Nothing drains credibility like "the system is slow today."
2. **Never change configuration in the room.** If the assessor questions a setting, acknowledge it, record it, and route it through corrective action afterwards. Live reconfiguration violates your own change-control logic and can create a second finding on the spot.
3. **Assign one person to records.** A staff member who knows the system retrieves whatever is asked, quickly. Making an assessor wait five minutes while people search menus does more damage than a modest gap honestly explained.
4. **Answer from the system, not from memory.** If a fact lives in a record, open the record. Verbal recall reads as improvisation; a timestamped record reads as a quality system.

## After the assessment: corrective action is a systems task

Nonconformities with a system root cause must be fixed in the system — configuration change, validation, evidence of effectiveness at the next internal audit. And remember that accreditation is a cycle: surveillance assessments sample traceability again. Laboratories that treat the runway as a one-off project usually re-live it every cycle; laboratories whose LIS produces clean evidence chains as a by-product of daily work find the next assessment quietly boring.

A note on scope: none of this requires the software itself to hold any certificate. The laboratory is the accredited entity. Marketing claims that a product is "ISO 15189 certified" should be treated as unverified vendor claims and are not a reason to pay more — what matters is what the system can demonstrate on the day.

## FAQ

**Q1: Can we prepare in the last month before the assessment?**
No. Assessors sample historical records; records back-filled in a rush have inconsistent timestamps and incomplete chains. The only cheap time to prepare is the day your quality system goes live.

**Q2: Does the LIS need its own accreditation or certification?**
No. ISO 15189 accredits laboratories, not software. The same is true under CAP and CLIA: the programme inspects the laboratory's demonstrated performance. Ask vendors for demonstrations of traceability and audit trails, not for certificates.

**Q3: We run on spreadsheets and paper logs. Is that disqualifying?**
Not automatically — small laboratories operate legitimately on paper under several regimes. The hard part is retrieval under sampling: producing a three-month-old critical-value record in seconds. Also watch for timestamp contradictions between parallel paper logs, which are a classic finding.

**Q4: What if the system fails during the assessment window?**
That is what the downtime plan is for: a documented fallback (paper templates), a tested recovery procedure, and a backfill mechanism afterwards. A failure with a rehearsed plan and archived exercise records is defensible; a failure with no records afterwards is not.

**Q5: Do we need interface standards like HL7 v2 or FHIR for accreditation?**
Accreditation standards do not mandate a messaging standard, but assessor questions about result integrity — who sent it, who verified it, what was amended — are far easier to answer when results arrive through controlled interfaces (HL7 v2, ASTM, or FHIR R4) rather than manual re-typing. The [interoperability checklist](docs/interoperability-checklist.md) covers the practical mapping.

## Related documents

- What inspectors actually ask for in the room, record by record: [Inspector evidence checklist](docs/inspector-evidence-checklist.md)
- Turn ISO 15189 clauses into a testable tender specification: [From clause to acceptance test](docs/iso15189-lis-requirement-spec.md)
- How US, EU/UK and ISO 15189 regimes differ: [Regulatory map](docs/regulatory-map.md)

---

**Disclosure:** The author provides LIS deployment and source-code licensing services and therefore has a commercial interest in this topic. Regulatory statements above are summaries; always verify against the current official text of ISO, CNAS, CAP and CLIA documents before compliance decisions. Third-party figures, where mentioned, are unverified.
