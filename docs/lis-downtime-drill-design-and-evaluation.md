# Designing and Running a LIS Downtime Drill: Scenarios, Injects, Observers and CAPA Closure

> Part of the [LIS / LIMS Selection Guide](../README.md). Last reviewed 2026-12-14.
> **Disclosure:** This is not an official document. The author provides LIS deployment and source-code licensing services. Regulatory statements summarise the issuing bodies' published frameworks — verify against the current official text (CLIA: [eCFR 42 CFR Part 493](https://www.ecfr.gov/current/title-42/chapter-IV/subchapter-G/part-493); CAP: [cap.org](https://www.cap.org); ISO 15189: [ISO](https://www.iso.org/standard/74221.html) or your national accreditation body) before a compliance decision.

---

## The question behind the question

Ask a laboratory director "do you have a downtime procedure?" and the answer is almost always yes — there is a document in the quality binder. That answer is not wrong; it is simply incomplete. The procedure says what the lab *would* do. The drill is where the lab actually *does* it, with a clock running and real people making decisions.

This article is deliberately narrow. It does not re-list the six records an assessor asks for (that artefact list is covered in [LIS downtime and disaster recovery](lis-downtime-disaster-recovery.md)). It deals with one thing: **how to design, run, and close out a single downtime drill** so that the record produced is defensible under CLIA, CAP, or ISO 15189:2022.

All three regimes converge on the same expectation. They do not certify the software; they assess the laboratory's ability to keep results trustworthy when the information system is unavailable. The artefact names and checklist numbers differ, so verify current numbering with your accrediting body rather than relying on any secondary summary — including this one.

---

## Before the drill: five decisions

A drill fails most often before it starts, because nobody wrote down what was being tested. Settle these five points before anyone touches the production system.

| Decision | What to define | Typical gap |
|---|---|---|
| Scenario | One primary scenario, at most one secondary | Four scenarios at once; none tested deeply |
| Roles | Named person for each role: incident lead, lab IT, bench supervisor, report signer, observer, scribe | "Relevant staff on duty" — nobody knows who owns what on the day |
| Inject list | For each inject: who announces it, at what time, by what means | "Simulate a power cut" with no agreed moment of announcement |
| Observation points | 1–2 binary checks per inject (done / not done) | Observers write impressions that cannot be verified afterwards |
| Pass criteria | Which checks must all pass, agreed in advance | The lab debates whether it passed only after finishing |

An **inject** is a deliberately introduced failure signal — a phone call, a disabled network port, a paper order form — that requires the team to respond through the real workflow. The quality of a drill is mostly a function of how specific the injects are.

---

## Four scenarios worth exercising

These four cover the common ways a laboratory information system becomes unavailable. Each row can be copied directly into a drill script.

| Scenario | Inject | Expected response | Observation point |
|---|---|---|---|
| Power loss / server down | "The host is down; estimated two hours" | Declare degradation, activate backup numbering, paper accessioning, notify clinical areas | Was the declarant authorised? Is the first manual number compliant? |
| Database unavailable | Workstations open but queries error | Grade the event, stop analyser entry, export the in-process specimen list | Did staff distinguish "slow" from "stopped"? Were in-process specimens missed? |
| Analyser interface lost | One chemistry analyser stops returning results | Manual transcription, mark instrument source, back-enter after recovery | Are manual results labelled with the instrument? Is the original testing time preserved? |
| Report printing fails | All printers unresponsive | Fail over to a backup print point, hand-sign and mark reports, notify clinicians | Is the "issued during downtime" mark present, with dual signature? |

If you cannot exercise all four in one year, start with **power loss and interface loss**. The first exposes whether the paper workflow actually exists; the second is easily hidden by the assumption that "the system is fine".

The interface scenario deserves extra attention where interoperability isHL7 v2 based or FHIR based. When the LIS cannot receive results, the failure is not just a missing interface message: orders, specimen identity, and result status stop reconciling across systems. Your script should state what staff do with a mismatched or pending order list, and how those records are reconciled after recovery.

---

## During the drill: a script with three columns

A timeline with actions alone is not enough. Write who acts and what evidence is left behind.

| Time | Action (owner) | Record produced |
|---|---|---|
| T+0 | Scribe announces inject; bench supervisor detects and reports to incident lead | Inject content, discovery time, grading rationale |
| T+5 | Incident lead declares degradation; lab IT notifies clinical areas, hospital IT and vendor | Declarant, notification targets and times |
| T+15 | Bench activates backup numbering; paper accessioning begins | First manual accession number, specimen count |
| T+45 | Report signer hand-issues reports, dual signature and mark | Report count, signer names |
| T+90 | Lab IT confirms recovery; verifies login, query, print, analyser link item by item | Recovery criteria ticked off |
| T+150 | Scribe and bench reconcile one by one: manual numbers against system records | Discrepancy list, reconciliation conclusion |
| T+180 | Incident lead closes the drill; observer submits the observation sheet | Close time, pass/fail judgement against pre-agreed criteria |

> The times above are an **example cadence, not a mandated limit**. Set your own according to specimen volume and shift pattern, and follow your own quality-system document.

The observer has one job: for every observation point, write "done / not done + evidence". Do not accept "went basically fine" — it cannot be checked later. Keep the observer independent of the people being assessed; self-assessment reliably produces zero findings.

---

## After the drill: evaluation and closure

The most valuable page of the drill record is the last one. Use three small tables.

**1) Evaluation dimensions** — mark each as done / partial / not done:

| Dimension | What it tests |
|---|---|
| Response time | Elapsed time from inject to declaration of degradation, against your own stated limit |
| Degradation execution | Manual numbering, paper accessioning and hand-issued reports complete and compliant |
| Notification chain | Clinical areas, hospital IT and vendor all reached; no omissions |
| Recovery verification | Login, query, print and analyser link each verified |
| Data reconciliation | Manual numbers matched to system records one by one; discrepancies resolved |

**2) Nonconformity log** — for each item: which check failed, what the evidence was, what it affected, who owns the fix, and the due date.

**3) Corrective-action closure** — each item must be **re-checked in the next drill record**: closed / still open, verifier name, verification method. An unclosed item is worse than an undiscovered one: it documents that the lab knew and did not act. This mirrors the logic of [change control documentation](lis-change-control-documentation.md) — every change needs an owner, a risk note, a rollback path and a named verifier.

---

## Five failure modes

1. **Tabletop only.** The lab can recite the procedure but has never performed a live switchover; the first question about actual outage duration has no answer.
2. **Prose scripts.** No timestamps, no roles, no record fields — the record is reconstructed from memory days later.
3. **Self-assessment.** The people who ran the drill also graded it, so the finding count is always zero.
4. **Findings never closed.** Last quarter's improvements do not appear in this quarter's record.
5. **Stale contacts.** The vendor engineer and the hospital IT contact have both changed; the first notification call goes nowhere.

---

## What the LIS must support

A drill cannot succeed if the software cannot execute the degradation path. Put these four requirements into an RFP or an upgrade specification:

1. **Configurable manual numbering** isolated from system-generated number ranges, so downtime accessions cannot collide with routine ones.
2. **Back-entry that preserves the original testing time** and marks the record as re-entered, rather than overwriting it with the entry timestamp.
3. **Tamper-evident audit logging** that survives degradation, so manual actions can be appended and traced afterwards.
4. **A restore that is actually testable** — ideally one command into a standby environment. Without it, nobody dares run a live switchover and the drill record stays theoretical forever.

The audit-trail and evidence items map onto the artefact list in the [inspector evidence checklist](inspector-evidence-checklist.md); the contract treatment of DR capability is covered in the [total cost of ownership worksheet](tco-worksheet.md).

---

## Common questions

**How often should a drill be run?**
A defensible pattern is a regular drill plus an additional one after any major change. Frequency is a decision for your own quality-system document and the current text of your applicable standard; this article deliberately gives no official number.

**Do we need a live switchover, or is tabletop enough?**
At least one live switchover per year — in a test environment or off-peak window — is the defensible position, with tabletop exercises as a supplement. Labs with tabletop records only should be ready to explain the last actual outage duration.

**How is a drill script different from the downtime procedure?**
The procedure is a standing rule document. The script is the execution plan for one specific drill: date, participants, injects, observation points and pass criteria. One procedure can support many scripts.

**We have no dedicated IT person. Who owns this?**
Name a part-time information officer, usually a technologist who knows the system, and put vendor response time, on-site commitment and a named backup contact into the contract in writing.

**What should the record contain?**
The script, attendance, inject and observation logs, evaluation table, nonconformity log, corrective-action closure, and the original recovery and reconciliation evidence. Without the closure table, the record proves the problems were noted but never solved.

---

## Related reading

- [LIS downtime and disaster recovery](lis-downtime-disaster-recovery.md) — the six-record artefact list that this drill feeds into
- [Change control documentation](lis-change-control-documentation.md) — owner, risk, rollback and verification for every change
- [Inspector evidence checklist](inspector-evidence-checklist.md) — what assessors physically ask to see
- [Offline & low-resource deployment](offline-low-resource-deployment.md) — designing the degraded mode before go-live
- [Regulatory map — US, EU/UK, ISO 15189 world](regulatory-map.md) — where continuity requirements sit in each regime

---

**Disclosure:** The author provides LIS deployment and source-code licensing services. The scenario framework, injects and observation points above come from implementation and inspection-support experience and are industry practice, not the official requirements of any accreditation body. Frequencies, grading scales and checklist numbering should be verified against the current official text of your applicable regime and your own quality-system documents.
