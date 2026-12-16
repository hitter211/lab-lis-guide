# The IQC Out-of-Control Record: What an Inspector Expects and How to Close It

> Series: [LIS / LIMS Selection Guide](../README.md) | Quality Records
> Last reviewed: 2026-12-16

When a quality-control rule is breached, the instrument stops being the problem and the **record** becomes the problem. Inspectors do not ask whether your laboratory "handled" the event. They ask to see the out-of-control (OOC) record, in the room, and they read it backwards: did the investigation actually support the conclusion, and were patient results protected?

This guide is about that single document — what triggers one, the fields a defensible record must contain, the investigation-to-closure workflow, and how a LIS makes the whole thing tamper-evident. It deliberately does **not** re-explain how to configure Westgard rules or targets in a LIS; that is covered in [Implementing IQC and EQA in a LIS](implementing-iqc-and-eqa-in-a-lis.md). What an assessor asks to see across a whole visit is in the [Inspector evidence checklist](inspector-evidence-checklist.md).

## Why this record carries disproportionate weight

QC is a daily habit; the OOC record is the proof that the habit means something. Across regulatory worlds the obligation is on the **laboratory**, not the software:

- **CLIA '88 (42 CFR Part 493)** requires laboratories to maintain QC records and, when a control is out of range, to take corrective action and document it before patient results are reported.
- **CAP** inspectors ask for the QC log and the corresponding corrective-action record side by side, and trace whether the corrective action preceded result release.
- **ISO 15189:2022** places internal QC and nonconformity handling under its management-system and pre-/post-examination requirements — an OOC event that affects results is a nonconformity with a documented investigation and effectiveness check.
- **21 CFR Part 11 / EU Annex 11** govern the electronic form of the record: attribution, tamper-evidence, and no silent overwriting of a released result.

No software is "CLIA certified" or "ISO 15189 certified". The system's job is to make it possible to produce a record that survives review — see the [Regulatory map](regulatory-map.md).

## When an OOC record is required

A record is not needed for every blemish on a Levey–Jennings chart. Raise one when:

- a control result breaches a rule and is judged **out of control** (not merely a warning under your defined multilevel procedure);
- control values drift toward the limit over consecutive runs without breaching a rule;
- proficiency testing or method comparison reveals a systematic bias traced back to internal QC;
- an instrument, reagent lot, calibration, environmental or operator change is followed by abnormal control behaviour.

A single point beyond 2 SD handled as a warning under a written procedure is normally logged, not escalated to a full OOC record. **That boundary must be written into your quality system** — if it is left to individual judgement, the same event will be recorded in one run and ignored in another, which is exactly what an assessor flags.

## Fields a defensible record must contain

| Field | What to capture | Common failure |
|---|---|---|
| Event identity | Date, analyte, instrument, control lot, rule breached | "OOC" with no rule named |
| Observation | Actual values, direction, which consecutive point | "Control high" with no numbers |
| Detected by / when | Who first saw it, at what time | All times back-filled to the same minute |
| Initial assessment | Reagent / calibration / instrument / environment / operator | Written as "resolved" |
| Corrective action | What was actually done, lot numbers, who authorised it | Action unrelated to the stated cause |
| Re-test result | Whether control is back in control, on which lot | "Recovered" with no evidence |
| **Patient-result impact** | Whether results in the affected window were released, recalled or re-tested | Left blank |
| Review and closure | Who closed it, when | No signature |
| Linked records | Calibration, maintenance, temperature-log references | No cross-references |

The last three are where records fail review. "No impact" without a stated basis is not a finding — it is a gap.

## The investigation-to-closure workflow

1. **Hold.** Suspend release of the affected analyte and lock the batch at the system level before anything else.
2. **Classify.** Confirm true OOC versus warning against the written rule set; record the rule and the values.
3. **Investigate.** Work through people, instrument, reagent, method and environment — operator, instrument state, reagent lot and expiry, calibration, temperature and humidity.
4. **Correct.** Do one thing aimed at the identified cause (replace reagent, recalibrate, service, retrain) and record the action and lot.
5. **Verify.** Re-run control; consecutive in-control results are required before resuming. Re-test patient samples where the impact assessment calls for it.
6. **Close.** Complete the impact assessment, obtain sign-off, archive, and cross-reference the calibration and maintenance records.

A record that stops at step 5 is incomplete. The impact assessment and the sign-off are what turn a technical fix into a closed quality event.

## Making the record electronic without making it fictional

Paper works, but it fails in three predictable ways: it gets back-filled, it cannot be reconciled with the control chart, and edits leave no trace.

A LIS should generate the OOC draft at the moment of the breach, pre-populating analyte, instrument, lot, rule and control values. The operator completes cause and corrective action; the impact assessment and closure require a higher permission level. Every edit must retain the original value, author, time and reason. The record then lives attached to the QC data rather than as an orphaned form. If the breach also required a configuration change, that change needs its own trail — see [Change control in a LIS](lis-change-control-documentation.md). If it escalates into a full outage, the handling belongs under [LIS downtime and disaster recovery](lis-downtime-disaster-recovery.md).

## Three recurring findings

1. **Back-filled records.** Written before an inspection from memory; dates no longer match the control chart.
2. **"Resolved" as a cause.** No evidence of what was investigated or changed.
3. **QC closed, patients forgotten.** Results were released during the OOC window and the impact field is empty.

## FAQ

**Is a warning the same as an out-of-control event?**
No. A warning is handled under the written multilevel procedure and normally logged; only a judged OOC event opens a full record. Define the boundary in the procedure.

**Does a small laboratory with no accreditation still need these records?**
Yes. Internal QC and corrective action are routine quality activities and the same records are what you rely on when a result is challenged.

**How long should the record be retained?**
Per your quality system and local regulation. The system should allow retention by record class rather than one blanket period.

**Does an electronic record count as a record?**
Yes — provided it is attributable and tamper-evident, shows who changed what, and can be retrieved and exported on demand.

**Can the system decide OOC for us?**
It can flag rule breaches, but classification and patient-impact judgement remain human decisions. "No alarm" is not the same as "no loss of control".

## Policy and sources

CLIA requirements are summarised from 42 CFR Part 493 (CMS); CAP expectations from the published LAP checklists; ISO 15189:2022 from ISO; electronic-record expectations from FDA 21 CFR Part 11 and EU Annex 11. Rule names are industry-standard terminology; thresholds and acceptance limits must come from your own quality-system documents. Always verify against the current official text before a compliance decision. This guide is not legal or regulatory advice, and no third-party performance figures are used.

## Disclosure

The author provides LIS deployment, source-code licensing and white-label services and therefore has a commercial interest in the selection topics discussed. Judge independently against your own situation.
