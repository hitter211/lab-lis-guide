# What "One Complete LIS" Actually Includes: A Scope Bill of Materials for Accredited Laboratories

> Series: [LIS / LIMS Selection Guide for Small & Mid-Size Laboratories](../README.md) | Scope & procurement
> Updated: 2026-12-26
> This guide does not repeat the cost ranges in [Total cost of ownership worksheet](tco-worksheet.md), the bid-normalisation procedure in [Why two LIS quotes are never comparable](lis-quote-comparison.md), the tender wording in [Writing a vendor-neutral LIS tender specification](vendor-neutral-lis-tender-specification.md), or the trial script in [Running a LIS demo that actually tests something](lis-demo-and-proof-of-concept-checklist.md). It answers one narrower question: **what is the unit of scope behind the phrase "a complete laboratory information system"?**

---

## 1. Why "complete" is not a standard product

A supplier who says "this is a complete LIS" is usually describing a default configuration, not a defined scope. In clinical laboratories, the word "complete" changes meaning across three regulatory worlds:

- **United States (CLIA / CAP / HIPAA):** CLIA certificate type determines the test menu, QC frequency, personnel records and retention rules the system must support. CAP checklists add inspection artefacts that an inspector expects to see in the room.
- **ISO 15189:2022 world:** accreditation bodies in more than 70 countries apply strengthened information-management requirements, including traceability, audit trails, corrected-report history and controlled records.
- **EU / UK (GDPR / UKAS / IVDR):** data-residency, processor agreements and the boundary between data-management software and IVD software shape what belongs in the package.

One principle holds in all of them: **accreditation attaches to the laboratory, not to the software.** No LIS is "CLIA certified" or "ISO 15189 certified". What a supplier can offer is a defined set of capabilities and records that lets the laboratory meet its own obligations. That is why a scope bill of materials, rather than a feature brochure, is the document to ask for.

## 2. Eight capability blocks in a defensible scope bill of materials

Treat the following as rows of a checklist that every bidder fills with **included / excluded / unit price if added**. The regulatory hooks are orientation only; verify the current official text for your jurisdiction.

| # | Capability block | What must be demonstrable | Regulatory hook |
|---|---|---|---|
| 1 | Order & specimen lifecycle | Order receipt, accessioning, barcode identity, every state change with timestamp and operator | Chain of custody (CLIA 42 CFR 493; ISO 15189:2022) |
| 2 | Result capture & verification | Result bound to method, instrument, reagent lot and operator; review and release steps; delta checks | Result review and competent release |
| 3 | Internal QC & external QA | Control lots and targets, Westgard multi-rule evaluation, release blocking, out-of-control closure, PT/EQA tracking and history | CLIA 42 CFR 493.801 / 493.803; CAP QC & PT checklists |
| 4 | Reporting & corrected reports | Reference ranges, units, abnormal flags, electronic sign-off; corrected reports preserve original value, author, time and reason | 21 CFR Part 11; ISO 15189 record control |
| 5 | Critical-value communication | Notification time, recipient, read-back confirmation, escalation when unreachable | CAP / CLIA critical-result requirements |
| 6 | Terminology & interoperability | Exportable local-code to LOINC mapping table; HL7 v2 ORM/ORU conformance statement; FHIR R4 ServiceRequest, Observation and DiagnosticReport; ASTM E1394 analyser support | LOINC; HL7 v2; FHIR R4; ASTM |
| 7 | Access, privacy & audit | Role-based access, unique user IDs, automatic logoff, field-level audit trail, configurable retention; BAA or DPA where hosted | HIPAA Security Rule; GDPR; 21 CFR Part 11 |
| 8 | Continuity & exit | Backup and restore test evidence, documented downtime mode, full structured export including code maps and audit history in a documented format | ISO 15189 information management; CAP / CLIA contingency planning |

A "complete" package that cannot demonstrate blocks 3, 4, 6, 7 and 8 on demand is a reporting tool, not an accredited-laboratory LIS. For the record-level version of this list, see the [Inspector evidence checklist](inspector-evidence-checklist.md).

## 3. Three interface termination points decide whether "complete" is real

Most scope disputes are not about screens. They are about where the supplier's responsibility stops.

1. **The analyser boundary.** Ask for an exact list of makes and models supported with bidirectional worklist and result capture, plus the fallback for instruments that only emit flat files or use a proprietary protocol. "Supports ASTM" is not a model list. A single-site lab with eight analysers can discover that only three are in the base scope.
2. **The EHR boundary.** Order download and result return require a named counterparty and a written split of who changes what. Demand a conformance statement for the exact HL7 v2 version or FHIR profile, sample ORM/ORU messages, a field-mapping document covering codes, units and abnormal flags, and a dated cooperating party on the EHR side.
3. **The national or public-health boundary.** Reporting to a national archive, reimbursement scheme or donor programme often requires country-specific identifiers, profiles and endpoints. "FHIR compliant" does not answer a country-specific requirement. Verify the local profile before calling the package complete.

Without these three boundaries in writing, "complete" means a laboratory island that exchanges nothing with the systems around it. The [Interoperability checklist](interoperability-checklist.md) turns this section into testable acceptance items.

## 4. Validation deliverables: the part most often outside the package

A working installation is not the same as a validated system. Under CLIA (42 CFR Part 493), CAP accreditation and ISO 15189:2022, the laboratory owns validation even when the vendor supplies templates. Before signing, establish who authors and signs:

- the user requirement specification (URS) and the traceability matrix;
- installation, operational and performance qualification protocols (IQ / OQ / PQ) or the local equivalent;
- test scripts with expected results, signed test records and a defined parallel-run period;
- training records with attendance and competency evidence;
- post-go-live change-control records, impact assessment and rollback confirmation.

Some suppliers include a validation template pack; some price it as a separate deliverable; with open-source systems the laboratory typically authors all of it. None of these answers is wrong, but leaving the question unanswered is how a "complete" package turns into an unbudgeted in-house project. See [Change control in a LIS](lis-change-control-documentation.md) for what the record must show after go-live.

## 5. Three scope footprints, without price tags

| Scope row | Bench / single workstation | Single-site accredited lab | Networked or multi-site |
|---|---|---|---|
| Sites and users | One site, low concurrent-user cap | One site, defined role matrix | Multiple sites with explicit site-add terms |
| Analyser interfaces | Few common models, often one-way | Named model list, bidirectional where supported | Named list plus per-device unit price for additions |
| EHR exchange | Manual or basic one-way export | Bidirectional HL7 v2 and/or FHIR with field map | Plus national profile, referral-network or archive reporting |
| QC / PT / evidence | Basic QC and corrected-report trail | Full IQC/EQA, critical values, competency and SOP control | Plus multi-site scope separation and consolidated audit |
| Validation and exit | Documented backup, structured export | Signed validation pack, downtime mode, export including code maps | Site-by-site validation and shared terminology governance |

Use this matrix to locate your laboratory first, then ask bidders to mark the exact row and cell they are quoting. This is a scope exercise, not a price list; for indicative cost ranges see [Total cost of ownership worksheet](tco-worksheet.md).

## 6. Five questions before accepting the word "complete"

1. **"Send the exclusions list."** If a supplier cannot state what is outside the package, the inclusions are not a scope.
2. **"Which exact analyser models are included, and at what unit price for the next one?"**
3. **"Can we export the local-code to LOINC mapping table and the audit history as files we keep?"**
4. **"Who writes and signs the validation scripts, and is that line in your quote?"**
5. **"What changes if we add a second site or a new instrument next year?"**

The answers belong in the contract as an attached scope schedule, not in an email thread.

## FAQ

**Q1: Is a "complete LIS" CLIA certified or ISO 15189 certified?**
No. CLIA certifies laboratories and ISO 15189 accredits laboratories. A LIS provides the controls and records those frameworks require; a hosted vendor may sign a BAA or DPA. Treat any product-level certification claim as a disqualifier.

**Q2: Does "complete" include every analyser interface we own?**
Only if the exact makes and models are listed in the scope schedule. Interface work is priced per device because protocols, field mappings and bidirectional behaviour differ. Ask for the unit price of additional devices before signing.

**Q3: If the system supports FHIR R4, is interoperability settled?**
No. FHIR R4 is a transport and API layer, not a finished integration. You still need a capability statement, working ServiceRequest / Observation / DiagnosticReport resources, a LOINC mapping table, and confirmation of the national or EHR-specific profile.

**Q4: Should validation be the vendor's responsibility?**
The laboratory retains accountability under CLIA, CAP and ISO 15189:2022. A vendor may supply templates, scripts or a signed validation package, but the lab must review and own the result. Decide the split explicitly and price it as a deliverable.

**Q5: Is an all-inclusive package safer than an itemised scope?**
An all-inclusive price without an attached boundary document is the riskier option. Scope clarity, not bundling, is what prevents disputes when you add an instrument, a site or a new reporting requirement.

## Sources and verification status

Framework references: CMS CLIA (42 CFR Part 493) and FDA 21 CFR Part 11; College of American Pathologists LAP checklists; HHS HIPAA Privacy, Security and Breach Notification Rules; ISO 15189:2022 and national accreditation bodies; Regenstrief Institute LOINC; HL7 v2 and FHIR R4; ASTM E1381 / E1394; EU MDCG software qualification guidance and GDPR. Links to issuing bodies are listed in the [regulatory map](regulatory-map.md) and [section 18 of the main guide](../README.md). Always check the current official text before a compliance or procurement decision. This guide summarises buyer-side scope practice; it is not legal advice and does not promise accreditation outcomes.

## Related documents

- [Total cost of ownership worksheet (USD)](tco-worksheet.md) — indicative cost lines
- [Why two LIS quotes are never comparable](lis-quote-comparison.md) — normalising bids before comparison
- [Writing a vendor-neutral LIS tender specification](vendor-neutral-lis-tender-specification.md) — turning scope into testable requirements
- [Interoperability checklist — LOINC, HL7 v2, FHIR R4, ASTM](interoperability-checklist.md) — verifying the interface boundaries
- [Running a laboratory information system demo that actually tests something](lis-demo-and-proof-of-concept-checklist.md) — turning a demo into evidence

---

**Disclosure:** The author provides LIS deployment, source-code licensing and white-label services, and therefore has a commercial interest in the scope model described above. No prices or accreditation outcomes are promised; verify every capability against your own laboratory's validation and official regulatory requirements.
