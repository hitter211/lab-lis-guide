# Change Control in a LIS: the Record an Inspector Asks For After Every Update

> Series: [LIS / LIMS selection and go-live guide](../README.md) | Regulatory & evidence
> Updated: 2026-12-11

A laboratory information system is never finished. Reference ranges get revised, report layouts change, instruments are added, users join and leave, and the vendor ships patches. Each of those changes can alter a result or the way a result is reported. In an accredited laboratory, that makes every change a potential evidence event — and the record you keep is what an assessor reads, not the intention you explain.

This article stays narrow on purpose. The general evidence pack an inspector asks for is covered in the [inspector evidence checklist](inspector-evidence-checklist.md); the way to turn accreditation clauses into acceptance tests is covered in [from clause to acceptance test](iso15189-lis-requirement-spec.md); the phase-by-phase preparation timeline is covered in [the accreditation runway](iso15189-accreditation-runway.md); and validation ownership at go-live is covered in [on-premise LIS deployment](on-premise-lis-deployment-validation.md). Here the only question is: **how do you control a change to the LIS after go-live, and what must the record show?**

## Why change control carries disproportionate weight

Change control is a cross-cutting process. One change touches sample flow, result calculation, report content, and access rights at the same time. That is exactly why assessors probe it: a single well-kept change record demonstrates traceability, risk control, and closed-loop responsibility in one artefact. Weak change control, by contrast, undermines every other record, because the assessor can no longer trust that the system producing those records is the system you validated.

In the United States, CLIA sets the floor and CAP checklists are what inspectors work from; electronic records and signatures also bring 21 CFR Part 11 into scope. In the EU/UK and in the 70-plus countries using ISO 15189:2022, the same expectations sit under information management, record control, and pre-/post-examination clauses. Regulators differ in wording, not in substance: show what changed, who approved it, how you proved it still works, and how you would undo it.

## Five changes that always need a record

A common failure is treating "change control" as synonymous with "software upgrade." These five categories all belong in scope:

| Category | Example | Why it gets missed |
|---|---|---|
| Configuration | Reference range, critical-value threshold | "It is only a number" |
| Report template | Layout, panel composition, patient fields | "Formatting is not a change" |
| Interface | New instrument, revised code mapping | "That is the engineer's job" |
| Access control | New account, role change, leaver revocation | "IT handles it" |
| Version | Upgrade, patch, database script | Recorded, but verification is thin |

Rule of thumb: **any change that can alter a result or the content of a report needs a record.**

## The ten fields a defensible change record carries

| # | Field | What "good" looks like |
|---|---|---|
| 1 | Unique ID | Sequential, traceable (e.g. CC-2026-0315) |
| 2 | Requestor and date | Named individual, not a department |
| 3 | Category and reason | Mapped to the five above, with the business reason |
| 4 | Change content | Before value → after value, item by item; no "improved" |
| 5 | Scope of impact | Which sections, analytes, and instruments |
| 6 | Risk assessment | Effect on result, report, and specimen flow |
| 7 | Rollback plan | Which version or value to restore, and who executes it |
| 8 | Approval | Sign-off beyond the requestor; high-risk changes get a second signer |
| 9 | Implementation record | Who did what, when, and any deviation from plan |
| 10 | Post-change verification | Who verified, what was tested, the conclusion, and the test evidence |

Fields 7 and 10 are where findings cluster. "Restore the old settings if there is a problem" is not a rollback plan; a bare "verified OK" is not verification.

## The six steps, end to end

1. **Request** — the requestor completes fields 1–6 and states the business reason.
2. **Assessment** — the LIS administrator evaluates technical impact and completes the rollback plan.
3. **Approval** — sign-off by risk tier, with an additional signer for high-risk changes.
4. **Backup** — capture a configuration and data snapshot before the change; record the restore point on the form.
5. **Implement and verify** — implementer and verifier sign separately; verification covers every affected analyte.
6. **Archive** — form, test evidence, and backup reference filed together under the same ID.

Steps 4 and 5 are the cheapest insurance and the most often skipped: **no backup, no change; the verifier is not the implementer.** Where records are electronic, the workflow should enforce both, and the audit trail behind them must be tamper-evident — the same single-field trail described in the [inspector evidence checklist](inspector-evidence-checklist.md).

## Three findings that recur

1. **Verbal changes.** "Set the critical value to 8" gets done, but no form exists, so nobody can say when or under whose authority it changed.
2. **Verification theatre.** The screen is glanced at and signed off; no sample is run and no historical data checked, so a mapping error surfaces later.
3. **Untracked access changes.** Leaver accounts stay live and temporary accounts linger — a finding in both ISO 15189 assessments and information-security reviews.

Fold these three into a monthly self-check rather than reconstructing forms before an assessment.

## What to require from the system

A form cannot compensate for a system that will not cooperate. Put these four capabilities in the requirement specification and test them during validation:

1. **Exportable, comparable configuration** — take a snapshot before the change and diff it afterwards.
2. **Tamper-evident audit trail** — who changed what, before and after values, timestamp, non-deletable.
3. **Traceable access control** — role and account changes in the same trail, with leaver revocation recorded.
4. **One-step rollback** — configuration and scripts can return to the previous version; otherwise the rollback plan is paper only.

These are the same underlying capabilities behind offline resilience and deployment validation — evaluate them together rather than as separate procurement checkboxes.

## Frequently asked questions

**Q1. How long must change records be retained?**
Follow your own quality system's rule, normally covering the accreditation cycle plus a margin. What matters is that the period is defined and applied consistently — do not shorten it informally.

**Q2. What if an urgent change cannot wait for approval?**
Use "act first, document after": record who authorised it and when, complete the form and retro-sign within the defined window, and still include the rollback plan and verification conclusion.

**Q3. Does a vendor's remote update count?**
Yes. Remote work needs the same form, approval, a witnessed or observed session, and post-update verification. The contract should oblige the vendor to supply a change record for every remote intervention.

**Q4. Does changing the paper size require a form?**
If the change affects report content or layout, use a simplified record. A purely environmental adjustment can go in the maintenance log under your own rules.

**Q5. Is an electronic form acceptable?**
Yes. What counts is a unique ID, traceability, resistance to tampering, and long-term retention. Electronic workflows must export to an archive and preserve change history.

## Compliance note and sources

Regulatory references are described by direction rather than by clause number: CLIA conditions, CAP checklist expectations, 21 CFR Part 11 for electronic records and signatures, EU GMP Annex 11 where applicable, and ISO 15189:2022 information-management and record-control requirements. Clause numbering and checklist wording change between editions, so always verify against the current published standard and your accrediting body's own documents. Retention periods and approval tiers are set by your own quality system, not by this article. No vendor pricing, market share or ranking figure is asserted here.

## Disclosure

The author provides LIS deployment and source-code licensing services, which is a commercial interest related to the selection advice above. Evaluate independently against your own requirements.
