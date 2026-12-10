# Implementing IQC and EQA in a LIS: from control lot to proficiency-test submission

> Series: [LIS / LIMS selection and go-live guide](../README.md) | Regulatory & evidence
> Updated: 2026-12-10

Quality control is not a folder of documents assembled before an inspection. Internal quality control (IQC) runs on every testing day, analyte by analyte; external quality assessment (EQA), or proficiency testing (PT), is submitted on a fixed schedule whether anyone is watching or not. The job of the laboratory information system in the middle is unglamorous but decisive: hold the control data, evaluate the rules, stop a result from being released when control fails, and keep the whole trail auditable.

This article stays narrow on purpose. The evidence an assessor will ask for is covered in the [inspector evidence checklist](inspector-evidence-checklist.md); how to turn accreditation clauses into acceptance tests is covered in [from clause to acceptance test](iso15189-lis-requirement-spec.md); the timeline is covered in [the accreditation runway](iso15189-accreditation-runway.md). Here the question is only this: **what has to be configured in the LIS, how should the workflow run day to day, and how do you test it before you sign?**

## 1. IQC, EQA and PT are three different jobs

| | IQC | EQA / PT |
|---|---|---|
| Question answered | Is my result stable today? | Is my result close to peer laboratories? |
| Cadence | Every testing day, per analyte | Fixed rounds set by the organiser |
| Sample source | Controls you buy | Samples issued by the organiser |
| System responsibility | Control registry, targets, rules, rejection workflow | Sample routing, result export, score entry, unacceptable-result investigation |

Organisations that blur the two usually end up with beautiful Levey–Jennings charts and a poor PT record. They are separate workflows and deserve separate configuration.

## 2. What IQC has to look like inside the LIS

**Control material registry.** Each control lot needs a lot number, expiry date, open-vial stability, and level (low / normal / high). Critically, the system must store *which* target mean and standard deviation are currently in use and *where they came from* — a 20-day within-laboratory estimate or the manufacturer's package insert. On a lot change, the prior lot's data must remain queryable; overwriting it destroys the traceability an assessor will look for.

**Charts and rule evaluation.** A Levey–Jennings plot is table stakes. The part that separates systems is whether the Westgard multirule engine is configurable per analyte. The common rule set is well known:

- **1-3s** — one point beyond ±3 SD (warning);
- **2-2s** — two consecutive points beyond ±2 SD in the same direction (reject);
- **R-4s** — the range between two points within a run exceeds 4 SD (reject);
- **4-1s** — four consecutive points beyond ±1 SD in the same direction (reject);
- **10x** — ten consecutive points on the same side of the mean (reject).

A system that hard-codes one fixed rule set, or applies the same rules to every analyte, will either over-flag stable assays or under-flag drifting ones.

**Rejection must block release.** This is the single most testable requirement, and the easiest to fake. If control fails but the LIS still lets the operator verify and release patient results from the affected run, the control programme is decorative. The correct behaviour is a hard lock on the affected run until the rejection is dispositioned.

**Rejection record, four fields.** Every rejection needs: the event (which rule fired, on which control level), the root cause (reagent, calibration, instrument, operator), the corrective action (recalibration, reagent change, repeat), and a patient-impact review (were any patient results already released from the affected window, and do they need review or repeat?). Omit any one of the four and the record will not survive an assessment.

## 3. What EQA / PT has to look like

**PT samples must travel the normal path.** In the United States, CLIA requires at 42 CFR §493.801 that proficiency-testing samples be tested in the same manner as patient specimens, and it prohibits interlaboratory communication about PT results. The same expectation sits inside ISO 15189 and CAP inspection practice. The LIS should flag a PT sample for tracking and reporting, and nothing more — no separate queue, no shortcut, no special handling. A laboratory that routes PT samples to its most experienced technologist with a fresh reagent has invalidated the exercise regardless of the score.

**Submission, return and investigation.** The system should export results in the organiser's required format, accept the returned score, and bind the score to the enrolment record. When a result is graded unacceptable, the workflow needs an investigation, a root cause, a corrective action and follow-up evidence. This mirrors the IQC rejection record, and it is a standard inspection target.

**Retention.** Enrolment records, submitted results and returned scores should live together and be retrievable years later. Spreadsheets work until the coordinator leaves.

## 4. Configuration and validation checklist

| Requirement | What to configure | How to verify at validation |
|---|---|---|
| Control traceability | Lot, expiry, open-vial stability, target source | Pick a control lot and trace every day and instrument it was used on |
| Rule engine | Westgard rules enabled per analyte | Change one analyte's rules and confirm immediate effect |
| Release blocking | Failed control locks the run | Force a rejection, then attempt to release a patient result |
| Rejection record | Event / cause / action / patient-impact | Open a historical rejection and check all four fields |
| PT routing | Normal workflow plus a tracking flag | Trace a PT sample through the full path |
| Score linkage | Enrolment record bound to returned score | Take one round and reconcile sample, submission and score |

Any row you cannot write a pass/fail test for should not be written into the contract.

## 5. Five questions for a vendor demo

1. Can Westgard rules be enabled per analyte, or is it one rule set for the whole system?
2. If control is rejected, can a user still force-release a patient result from that run?
3. On a control lot change, do the previous lot's chart and data survive?
4. Does the EQA export match our organiser's template, or does someone re-key it?
5. Can an ordinary operator edit QC or PT data, and is the edit logged?

Vague answers to these five are a stronger signal than a polished demo. For the wider scoring framework, see the [RFP scorecard](rfp-scorecard.md).

## 6. Three failure modes to watch for

1. **Charts nobody reads.** Graphs are produced daily, rules are never reviewed, and results are released anyway. The software is fine; the process is not.
2. **Rejection records written after the fact.** A form is filled in to satisfy the file, with "handled" as the cause. Assessors and automated review both recognise template filler.
3. **PT samples on a private track.** Special handling to protect the score is exactly the behaviour the rules prohibit.

## FAQ

**Q1. Do we need to configure QC properly if no assessment is scheduled?**
Yes. Release blocking and patient-impact review are core to medical quality and to defending a result in a dispute, independent of any inspection.

**Q2. Are more Westgard rules always better?**
No. More rules mean more false rejections and a team that learns to override them. Two to four rules chosen for the analyte's stability is usually the right balance.

**Q3. Should QC data ever be editable?**
Corrections are legitimate, but the original value, editor, timestamp and reason must be retained. A system that allows silent edits is a finding waiting to happen.

**Q4. If our EQA score is poor, is it the software's fault?**
Usually not. The score reflects the measuring system and the operator. The LIS can guarantee identical handling and a complete trail; it cannot make an inaccurate method accurate.

**Q5. Is the QC module normally included in the licence?**
Not always. Some vendors price QC and EQA reporting as add-on modules. Ask before signing which functions are included and which are separately charged.

## Compliance note and sources

Regulatory references are cited by section where a stable public citation exists (for example, CLIA proficiency-testing requirements at 42 CFR §493.801). ISO 15189:2022 quality-assurance expectations and CAP checklist requirements are described by direction rather than by clause number, because clause numbering and checklist wording change between editions; always verify against the current published standard and the accrediting body's own documents. Rule names such as 1-3s and R-4s are common industry terminology, not quotations from any standard; your own quality manual defines the thresholds you must apply. No vendor pricing, market share or ranking figure is asserted here.

## Disclosure

The author provides LIS deployment and source-code licensing services, which is a commercial interest related to the selection advice above. Evaluate independently against your own requirements.
