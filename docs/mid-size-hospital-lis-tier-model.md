# Sizing a Mid-Size Hospital LIS by Workload and Interface Count: A Three-Tier Specification Model

> Series: [LIS / LIMS Selection Guide for Small & Mid-Size Laboratories](../README.md) | Sizing & validation
> Updated: 2026-12-29
> This guide is not a translated version of the Chinese buyer article, and it does not repeat the eight capability blocks in [What "One Complete LIS" Actually Includes](complete-lis-package-scope-bill-of-materials.md), the scoring model in [RFP vendor scorecard](rfp-scorecard.md), the clinic path in [When a clinic laboratory outgrows its spreadsheet](clinic-lab-lis-scale-up-path.md), or the bid-normalisation steps in [Why two LIS quotes are never comparable](lis-quote-comparison.md). It answers one question those documents leave open: **given a 100–500 bed hospital, how do you calculate which configuration tier is enough before you ask for a quote?**

---

## 1. Why bed count is the wrong sizing input

Requests for proposals in mid-size hospitals often start with "we are a 250-bed hospital, send us your standard configuration". Bed count is a weak predictor of laboratory workload. Two hospitals of the same size can differ by a factor of three in daily specimens, analyser count, and the share of instruments capable of bidirectional communication.

In CLIA (42 CFR Part 493), CAP checklists and ISO 15189:2022 environments, the consequences of getting this calculation wrong are not merely cosmetic:

- **Undersizing** leaves the laboratory without electronic QC gating, critical-value read-back, or adequate audit depth on the day an assessor asks for records.
- **Oversizing** creates modules nobody owns, local-code tables nobody maintains, and a validation burden the laboratory cannot finish before the target go-live date.

The defensible approach is to size from **measured workload and interface topology**, then translate the result into a tier with an explicit validation deliverable list.

## 2. Four inputs that actually determine the tier

Collect these four numbers from the laboratory itself before contacting vendors. They are measurable, not marketing claims.

| Input | How to measure it | Why it drives the tier |
|---|---|---|
| Daily specimen volume (average and peak) | Count accessions on a typical weekday and the busiest morning | Sets concurrent-user capacity, barcode series, worklist throughput and print peak |
| Analyser inventory and bidirectional ratio | List make, model, interface type (ASTM E1381/E1394, HL7, proprietary, flat file) and whether worklist download works | Bidirectional interface count is the dominant implementation and re-validation workload |
| EHR order/result exchange | Confirm whether orders arrive and results return electronically, and who modifies the counterparty side | Determines the interface contract, field map and parallel-run design |
| Section structure and assessment target | Single bench vs chemistry / immunoassay / microbiology sections; CLIA, CAP, ISO 15189:2022 or national EHR maturity programme | Determines required QC rules, critical-value closure, access control and record retention |

A laboratory that runs 300 accessions a day across six bidirectional analysers has a very different requirement from one that runs 300 accessions across two analysers and three manual benches, even at the same bed count.

## 3. A three-tier sizing model for 100–500 bed hospitals

Treat the tiers as **specification envelopes**, not product editions. A supplier may call any of them "standard"; what matters is which cells they sign for. No prices are stated here; for indicative cost lines see [Total cost of ownership worksheet](tco-worksheet.md).

| Tier | Typical measured profile | Required system capabilities | Validation evidence the laboratory must own |
|---|---|---|---|
| **Tier 1 — Connected bench** | Lower volume, few analysers, mostly one-way capture, no accreditation deadline | Accessioning, barcode identity, result entry, report printing, basic role separation | Sample-to-report walkthrough, user-access test, backup/restore test, documented downtime procedure |
| **Tier 2 — Full department** | 100–500 beds, independent laboratory, bidirectional analysers, EHR order/result exchange, CLIA/CAP or ISO 15189 target | Tier 1 plus IQC with rule evaluation and release blocking, critical-value notification with read-back, reagent inventory, controlled report templates, electronic sign-off and corrected-report trail | IQ/OQ/PQ or local equivalent, Westgard rule verification, critical-value simulation, barcoded specimen audit trail, parallel-run reconciliation, training and competency records |
| **Tier 3 — Networked / referral hub** | Multi-site hospital group, regional referral or shared-services laboratory, external-result acceptance | Tier 2 plus site-scoped permissions, terminology mapping governance, external-result provenance, consolidated audit and structured export | Site-isolation test, LOINC/HL7/FHIR field-mapping verification, provenance check on imported results, multi-site downtime and recovery reconciliation |

The tier boundary that surprises buyers most often sits between Tier 1 and Tier 2: **the moment a laboratory seeks CLIA, CAP or ISO 15189 compliance, electronic QC gating and complete traceability stop being optional**, regardless of how small the specimen volume is. Conversely, a laboratory with no accreditation target and two analysers does not need Tier 3 terminology governance on day one, though it should secure an exportable code map in the contract.

## 4. Translate the tier into interface acceptance tests

Under CLIA, CAP and ISO 15189:2022, **accreditation attaches to the laboratory, not to the software**. No LIS is "CLIA certified" or "ISO 15189 certified". The laboratory must demonstrate that the specific installation works as intended, which makes tier-specific interface evidence the real deliverable.

For Tier 2 and Tier 3, require these five tests against your own instruments and EHR — not against a vendor sandbox:

1. **Bidirectional order-to-result test**: send an order through HL7 v2 ORM/OML or FHIR ServiceRequest, confirm worklist download to the exact analyser model, and trace the returned ORU or Observation back to the correct accession and patient.
2. **Terminology and unit parity**: verify the local-code to LOINC mapping, reference ranges, units and abnormal flags across at least the laboratory's highest-volume tests; confirm dual coding where required.
3. **QC and release-blocking test**: introduce an out-of-control QC result and confirm that patient results are held, that the investigation record can be opened, and that release requires documented closure. See [The IQC out-of-control record](iqc-out-of-control-record.md) for the record fields an assessor expects.
4. **Critical-value closure test**: simulate a panic value and capture notification time, recipient identity, read-back confirmation and escalation path.
5. **Correction and exit test**: amend a released result and verify that the original value, author, timestamp and reason remain visible; then export results, code maps and audit history in a documented, readable format.

Each test needs a written protocol, expected result, executed record and named sign-off. The [Interoperability checklist](interoperability-checklist.md) and [Inspector evidence checklist](inspector-evidence-checklist.md) extend these into audit-ready checklists.

## 5. Where mid-size hospitals overspend or under-specify

Three patterns recur across 100–500 bed hospitals:

- **Buying for a future that is three years away.** Full multi-site governance and regional reporting purchased before any second site exists consume implementation capacity that the laboratory needs for basic validation.
- **Treating "supports ASTM / HL7 / FHIR" as a model list.** A standards claim is a capability statement, not proof that your specific analyser and EHR version exchange cleanly. Demand the exact model list and a dated field map.
- **Leaving validation ownership ambiguous.** A vendor may supply templates or a signed validation pack, but the laboratory stays accountable under CLIA 42 CFR Part 493, CAP and ISO 15189:2022. Put the author, reviewer and sign-off owner for every protocol into the statement of work.

For a record of how post-go-live changes must be controlled once the selected tier is running, see [Change control in a LIS](lis-change-control-documentation.md).

## FAQ

**Q1: Can a small CLIA laboratory stay in Tier 1 if volume is low?**
Only if its certificate type and payer or accreditation obligations do not require electronic QC gating, critical-value documentation and full audit trails. In practice, most laboratories aiming at CAP or ISO 15189:2022 land in Tier 2 regardless of specimen count.

**Q2: How do I know whether our analysers need bidirectional interfaces?**
Ask the manufacturer for the interface specification and check whether the LIS can download a worklist and receive results automatically for that exact model. If it only emits flat files, treat it as one-way capture and budget for manual verification or a middleware decision.

**Q3: Is FHIR R4 enough to settle the EHR integration?**
No. FHIR R4 defines transport and resources such as ServiceRequest, Observation and DiagnosticReport, but you still need the applicable national or EHR-specific profile, a capability statement, a field map and a working end-to-end test with sample messages.

**Q4: Should we buy Tier 3 up front to avoid a later upgrade?**
Not by default. Upgrade clauses matter more than extra modules: secure a written path for additional sites, additional analyser interfaces at locked unit prices, and export of the terminology map before you sign Tier 2.

**Q5: Who signs the validation records in an open-source deployment?**
The laboratory. With an open-source system the laboratory typically authors the URS, protocols, scripts and evidence itself, so the tier decision should be made jointly with whoever will maintain that evidence after go-live.

## Sources and verification status

Framework references: CMS CLIA (42 CFR Part 493), CAP laboratory accreditation checklists, ISO 15189:2022 and national accreditation bodies, HHS HIPAA rules, FDA 21 CFR Part 11, HL7 v2 and FHIR R4, Regenstrief LOINC, and ASTM E1381 / E1394. Issuing-body links are listed in the [regulatory map](regulatory-map.md). Verify the current official text for your jurisdiction before making a compliance or purchasing decision; this guide is buyer-side sizing practice, not legal advice, and it does not promise accreditation outcomes.

## Related documents

- [What "One Complete LIS" Actually Includes: A Scope Bill of Materials](complete-lis-package-scope-bill-of-materials.md) — turning a tier into an itemised scope
- [Buying a LIS for a small or community laboratory](small-lab-lis-procurement.md) — procurement route for smaller sites
- [LIS for rural and district hospitals: the referral-network problem](rural-hospital-lis-referral-network.md) — referral networks and Tier 3 context
- [Implementing IQC and EQA in a LIS](implementing-iqc-and-eqa-in-a-lis.md) — configuring the Tier 2 QC controls
- [Running a laboratory information system demo that actually tests something](lis-demo-and-proof-of-concept-checklist.md) — turning a demo into executable evidence

---

**Disclosure:** The author provides LIS deployment, source-code licensing and white-label services, and therefore has a commercial interest in the sizing model above. No prices or accreditation outcomes are promised; verify every capability against your own laboratory's validation and official regulatory requirements.
