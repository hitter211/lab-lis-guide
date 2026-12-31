# Evaluating Laboratory Information System Source Code: A Due-Diligence Checklist Before You Accept a Download

> Guide: [LIS / LIMS Selection Guide for Small & Mid-Size Laboratories](../README.md) | Evaluation & acquisition
> Updated: 2026-12-31
> Scope: this article covers what to verify **after** you obtain a codebase, not which vendor to shortlist. For comparing options, see [Open-source LIS landscape](open-source-lis-landscape.md); for functional demonstrations, see [Running a laboratory information system demo that actually tests something](lis-demo-and-proof-of-concept-checklist.md).

---

## 1. Bottom line

1. **"Source code download" means three different things.** A public open-source repository, a demo archive, and a contractually licensed source delivery carry completely different rights and completely different proof of production readiness.
2. **A successful build is not a deployable clinical system.** The behaviour that matters in a laboratory is hidden in the code: corrected-result history, quality-control failure blocking, critical-result acknowledgement, bidirectional instrument communication, and audit trails.
3. **Owning the code does not transfer regulatory accountability.** Under CLIA, CAP and ISO 15189:2022, the laboratory remains responsible for validating the system it uses, whoever wrote it.

## 2. Three things that get called "source code"

| Category | Typical source | Legitimate use | Do not assume |
|---|---|---|---|
| Public open-source repository | Code hosting platforms | Architecture study, internal prototypes, a base for an in-house build | Closed-source commercial redistribution, or removal of licence notices |
| Demo / training archive | Forums, file shares, course materials | Reading UI patterns and rough data models | Production database scripts, security hardening, or any commercial right |
| Licensed source delivery | Signed agreement with a supplier | In-house maintenance, white-label delivery, local workflow changes | That the supplier still carries every operational and compliance obligation |

**First gate:** identify the exact file that states the commercial permissions before investing engineering time. An archive with no licence file and no signed grant is not an acquisition candidate, however complete the interface looks.

## 3. Seven checks before you trust a download

| # | Check | What to inspect | Failure mode if skipped |
|---|---|---|---|
| 1 | Licence and IP chain | Licence text, commercial and rebranding rights, third-party component licences | Legal exposure or inability to deliver a branded product |
| 2 | Delivery completeness | Backend, frontend, schema and migration scripts, dependency manifest, build and deployment notes | Rebuilding from guesswork and slipped timelines |
| 3 | Reproducible build | Fresh compile, database initialisation and startup in an isolated environment following the supplied docs | You received a snapshot, not a reproducible codebase |
| 4 | Real clinical logic | Locate the implementation of report amendment, result release rules, QC failure handling and critical-result notification | A polished UI wrapped around placeholder logic |
| 5 | Configurable interfaces and dictionaries | Test panels, reference ranges, instrument protocols and EHR mappings as configuration rather than hard-coded values | Every new site requires a source fork |
| 6 | Audit trail and access control | Who changed what, before and after values, timestamps, reasons, role separation | No defensible record during an inspection |
| 7 | Upgrade and exit terms | Version upgrade path, security patch policy, and code availability if maintenance stops | Being locked to one unpatched release |

Checks **1, 3 and 6** are decisive: permission to use, proof that the delivery is real, and evidence that the system can withstand inspection. Fail any one and the remaining five are academic.

## 4. Validation ownership: the clause nobody reads

In the United States, CLIA (42 CFR Part 493) and CAP expectations place method and system verification with the laboratory. ISO 15189:2022 requires documented confirmation that information-system functions meet stated requirements before use. Where electronic records and signatures are in scope, FDA 21 CFR Part 11 in the US and EU Annex 11 in Europe add expectations around authentication, audit trails and record integrity.

A source-code licence can give you the right to modify a workflow. It cannot give you someone else's validation result for your instruments, your interface endpoints, your users and your locales. Plan for a site-specific validation pack: installation qualification, operational qualification of the exact functions used, performance qualification on real workflow paths, and documented change control whenever the code is modified. The [regulatory map](regulatory-map.md) and [inspector evidence checklist](inspector-evidence-checklist.md) list the issuing bodies and the record families to prepare.

This is why a "free" codebase can be the most expensive route for a laboratory without a developer and a tester on staff. Budget for ongoing maintenance as a permanent operating line, not a one-time build.

## 5. Interoperability has to live in the code

Brochures mention HL7 and FHIR; source code shows whether integration is real. Look specifically for:

- **Instrument communication:** ASTM E1381 / E1394 framing or vendor-specific bidirectional drivers, with explicit handling of retransmission, timeouts and unmapped codes.
- **EHR exchange:** HL7 v2 ORM/ORU message construction, acknowledgement handling, and FHIR R4 resources such as DiagnosticReport, Observation and Provenance where modern endpoints are required.
- **Terminology:** LOINC mapping stored as maintainable data rather than buried in source files, plus local code sets that can be edited without a recompile.
- **Failure visibility:** a rejected message or unmatched instrument code should produce a visible exception and an operator action, not a silent drop.

Use the [interoperability checklist](interoperability-checklist.md) to turn these into acceptance tests before signing anything.

## 6. A three-step safe evaluation run

1. **Isolated clean build.** Compile, initialise the database and start the service from the supplied instructions on a standalone machine. Log every manual workaround; those workarounds are your future maintenance burden.
2. **Synthetic data across three workflows.** Walk outpatient, inpatient and urgent care paths from order to verified report, using 20–30 representative analytes with units, reference ranges and abnormal flags. Never use real patient names, identifiers or results in an evaluation environment.
3. **One instrument plus one test interface.** Connect one representative analyser and one test EHR channel on a non-production endpoint. Compare field mappings and returned results against the source system. Reuse the structured approach in [Running a laboratory information system demo that actually tests something](lis-demo-and-proof-of-concept-checklist.md).

Keep the build log, mapping table, exception list and fix confirmations. That folder is the evidence that the code is deliverable, and it is also the starting point for your validation file.

## 7. Five recurring failure modes

- **"It starts, therefore it works."** Startup proves deployment, not clinical behaviour, interface correctness or audit integrity.
- **Copyleft surprises.** Some licences require derivative works to remain open. Confirm commercial and rebranding rights in writing before building a product on top of the code.
- **Partial delivery.** Frontend only, compiled artifacts only, or schema without migration scripts. Put the exact file inventory in the contract.
- **No maintenance capacity.** Upgrades, defect fixes and new instrument drivers need an owner. If none exists, consider [Partner with us](partner-with-us.md) or a licensed standard product instead of a raw codebase.
- **Skipping scope discipline.** Evaluate licence clarity, delivery completeness and maintainability as weighted criteria alongside features, using [RFP vendor scorecard (100 points)](rfp-scorecard.md) as a starting structure.

## FAQ

**Q1: Can I deploy a hospital management system found in a public repository?**
Not by default. Public availability is not a commercial licence, and it says nothing about clinical validation, security hardening or deployment support. Check the licence text and run the seven checks first.

**Q2: What is the practical difference between a source-code licence and a standard product?**
A source licence gives you modification rights and transfers merge, patch, interface-adaptation and testing work to your team. A standard product keeps version delivery with the supplier, at the cost of less control over internals.

**Q3: Which delivery items are most often missing?**
Database migration scripts, dependency and build instructions, interface field documentation, and test cases or an operations manual. Without them, a complete-looking archive is still hard to rebuild independently.

**Q4: May I remove the original vendor branding?**
Only if the signed licence explicitly permits rebranding and redistribution. Never infer that right from the fact that source files were delivered.

**Q5: How do I prove the downloaded code can pass my own acceptance?**
Run a clean build, execute synthetic-data workflows and one real test interface, and archive the build log, message samples, defect list and closure records. Functional demonstration and site acceptance are different standards.

## Sources and verification status

Framework references: CMS CLIA (42 CFR Part 493); College of American Pathologists LAP checklists; ISO 15189:2022 and national accreditation bodies; FDA 21 CFR Part 11; EU Annex 11; HL7 v2 and FHIR R4; Regenstrief Institute LOINC; ASTM E1381 / E1394. Links to issuing bodies are listed in the [regulatory map](regulatory-map.md) and [section 18 of the main guide](../README.md). Licence terms must be read from the official licence text of the specific codebase. Always check current official sources before a compliance or procurement decision. This guide summarises buyer-side due diligence; it is not legal advice and does not promise accreditation outcomes.

## Related documents

- [Open-source LIS landscape](open-source-lis-landscape.md) — comparing available routes before choosing one
- [Running a laboratory information system demo that actually tests something](lis-demo-and-proof-of-concept-checklist.md) — functional evidence from a demonstration or POC
- [Interoperability checklist — LOINC, HL7 v2, FHIR R4, ASTM](interoperability-checklist.md) — turning interface claims into tests
- [On-premise LIS deployment: data residency, validation, and six tests before go-live](on-premise-lis-deployment-validation.md) — deployment and validation ownership
- [Licence model: perpetual or subscription for a LIS](licence-model-perpetual-vs-subscription.md) — five-year ownership and support ledger

---

**Disclosure:** The author provides LIS deployment, source-code licensing and white-label services, and therefore has a commercial interest in the evaluation approach described above. No prices or accreditation outcomes are promised; verify every capability against your own laboratory's validation and official regulatory requirements.
