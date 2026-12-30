# Closing the Critical-Result Loop in a Laboratory Information System

> Series: [LIS / LIMS selection guide for small and mid-size laboratories](../README.md) | Interoperability & evidence
> Updated: 2026-12-30

Most laboratory information systems handle critical results the same way: a flag on the result row, a pop-up at the bench, and an outbound SMS. That is a notification, not a loop. When an assessor or a plaintiff's lawyer asks who received the potassium value of 7.1 mmol/L at 02:14 and what happened next, the answer has to come out of the system as a record, not out of memory.

## 1. What the rules actually require

Critical-result reporting is one of the few laboratory obligations written as a human hand-off, and every regime phrases it in terms of receipt rather than transmission.

| Framework | Requirement in plain terms | Record the LIS must produce |
|---|---|---|
| US CLIA, 42 CFR 493.1291(g) | Critical results must be reported promptly to the ordering practitioner, or to someone authorized to receive them | Timestamped report to a named individual, not just an outbound message |
| CAP inspection (critical-result policy items) | A written policy defines critical values, who may report, who may receive, timeframes, and documentation | Read-back documented, time limits met, policy reviewed with the lab director |
| ISO 15189:2022, reporting of results | Results, including critical results, are reported accurately and promptly, with notification recorded | Traceable notification, escalation when no acknowledgement is returned |
| 21 CFR Part 11 / Annex 11 (where e-records apply) | Record integrity, audit trail, signature attribution | Tamper-evident trail of each status change and who made it |

An assessor does not sample the notification rate. They sample individual records and read the timestamps in order. A single gap where "sent" was recorded but "received" was left blank is enough to open a finding. The general evidence categories that inspectors work through are listed in the [inspector evidence checklist](inspector-evidence-checklist.md), and the clause-to-test translation for accreditation is in [From clause to acceptance test](iso15189-lis-requirement-spec.md).

## 2. The six stages, and where each one is owned

1. **Threshold governance.** Critical limits per analyte, age band, and care setting, with change approval, effective date, and version history. When a limit changes, historical records must still show the limit that applied at the time.
2. **Detection and pre-release double check.** A result that crosses a limit is blocked from release until a second person confirms it, or the same person confirms twice on night shift, with both events separately recorded. Repeat-critical analytes trigger a repeat test before reporting.
3. **Routing.** Inpatient and outpatient pathways differ. Inpatient goes to the ward or nurse station and then the responsible clinician; outpatient goes to the ordering practitioner and, in most policies, to the patient for return advice. Routing rules belong in the system, not in a clerk's head.
4. **Read-back and acknowledgement.** The receiver reads the value back, the LIS captures the receiver identity and timestamp, and the value read back is stored — not just "acknowledged".
5. **Action and closure.** The clinician's action is recorded either in the LIS or written back from the EHR. The loop closes only when an action or a documented clinical decision exists.
6. **Escalation and analysis.** If no acknowledgement arrives within the site-defined interval, the system escalates along a named chain — charge nurse, medical ward, or on-call administrator — and logs the escalation. Monthly review covers time-to-acknowledge and unreachable-notification cases, not only the total count.

Stages 1 and 2 are the laboratory's. Stages 3 to 6 straddle the LIS, the EHR, the nurse call system, and sometimes a messaging gateway. That boundary is where procurement usually goes wrong.

## 3. Ten fields to demand in the exported register

Whatever the screen looks like, the exported critical-result register should reliably yield:

1. Patient identifier, encounter type (inpatient, ED, outpatient), location and bed
2. Order and specimen identifiers, analyte, value and units, threshold version
3. Pre-release checkers (two, or one person twice) and check timestamps
4. First notification time, channel, and delivery state
5. Receiver identity, read-back value, acknowledgement time
6. Ordering practitioner and time notified
7. Action summary or EHR closure state
8. Escalation target and escalation time, if any
9. Full status audit trail with prior values and reason for amendment
10. Closure time and closing user

Putting these ten fields into a tender specification changes the conversation from "supports critical value management" to something a buyer can test. Wording patterns that stay vendor-neutral are covered in [Writing a vendor-neutral LIS tender specification](vendor-neutral-lis-tender-specification.md).

## 4. The interface trap: protocol ACK is not a human acknowledgement

This is the most common structural defect in systems that claim to be closed-loop. An HL7 v2 ORU^R01 message leaves the LIS, the EHR returns an ACK, and the LIS marks the notification as delivered. But an application-level ACK means the message parsed. It says nothing about whether a nurse read it.

In HL7 v2 terms, treat the ACK as transport confirmation only, and carry human acknowledgement back as a separate observation or order status change — or, in a FHIR R4 world, model it explicitly:

- `DiagnosticReport.status = final` plus `DiagnosticReport.conclusion` for the released result
- `Communication` with `sender`, `recipient`, `payload` (the read-back value) and `sent` timestamp for the notification
- `Task` with `status` and `owner` for the escalation step when acknowledgement is overdue
- `Provenance` linking the above to the agent and device that recorded each transition

Whether you use v2 or FHIR, the design rule is the same: the LIS must hold a notification state machine with at least sent, delivered, acknowledged, escalated, and closed — and only the last two may be set from a human action. The wider interface surface is mapped in the [interoperability checklist](interoperability-checklist.md).

## 5. Five validation tests to run before go-live

1. **Pre-release block.** Enter a value above the critical limit for a non-repeat analyte. Confirm the result cannot be released without a second confirmation, and that both identities appear in the register.
2. **Night-shift single-user double confirmation.** Log in as one user and confirm twice. The record must show two distinct events by the same person, flagged as a single-user confirmation, not a hidden bypass.
3. **Gateway down.** Disable the SMS or middleware channel. The notification state must read "not delivered" and the escalation timer must still start. Systems that log "notified" here fail the test.
4. **No acknowledgement.** Do not acknowledge. Confirm escalation fires at the configured interval to the named chain and that both events are time-stamped.
5. **Three-month retrospective pull.** Export one critical result from three months earlier. You should get the full time-ordered trail, the threshold version in force then, and the read-back value.

A validation pack for a site is not the same thing as a vendor demo; the distinction and a running script are in the [demo and proof-of-concept checklist](lis-demo-and-proof-of-concept-checklist.md). For sizing how many concurrent notification paths a mid-size organisation needs, see [Sizing a mid-size hospital LIS](mid-size-hospital-lis-tier-model.md).

## 6. Three failure modes that recur

- **Thresholds kept in a spreadsheet.** New analytes or paediatric age bands never reach the LIS, producing silent misses. Require thresholds to live in the system with versioning and approval.
- **Send equals receive.** A gateway delivery receipt is treated as closure. Require an explicit read-back acknowledgement and an escalation rule.
- **Paper register as the fallback.** Paper can be filled in later; timestamps and amendment history cannot be trusted. Assessors read the time sequence, not the handwriting.

## FAQ

**Q1: Does CLIA require a read-back?**
CLIA at 42 CFR 493.1291(g) requires prompt reporting to the ordering practitioner or an authorized individual and requires the laboratory to have a written policy for critical results. Read-back is a widely adopted policy element and a CAP expectation; the enforceable obligation in the LIS is a recorded, timely notification to a named recipient.

**Q2: Our EHR acknowledges every message automatically. Is that enough?**
No. The protocol acknowledgement confirms receipt by the receiving system, not by a person. Store it as transport state and keep human acknowledgement as a separate event with a user identity.

**Q3: Who counts as an authorized receiver?**
Each laboratory defines this in policy — typically the ordering practitioner, a covering clinician, or a registered nurse on the ward. The LIS should carry a receiver directory so the record names a role and a person rather than a free-text string.

**Q4: How should the critical-result rate be measured?**
Separate at least three measures: time from result verification to notification, time from notification to acknowledgement, and escalation compliance when acknowledgement is overdue. A single "notification success rate" hides the failures that matter.

**Q5: Is a standalone LIS without an EHR able to close the loop?**
Yes, if it records the read-back by the receiving clinician with identity and time, and provides an escalation path. What it cannot do is prove clinical action unless that action is entered back into the same system.

## Policy note and disclosure

Regulatory references are to the published texts: 42 CFR 493.1291(g) (CLIA), ISO 15189:2022 reporting requirements, and 21 CFR Part 11 / EU Annex 11 for electronic records where they apply. This article is a selection and validation guide, not legal or accreditation advice; timeframes and receiver roles must follow each laboratory's own approved policy. No third-party market statistics are cited; any figures attributed to vendors are unverified claims.

The author provides LIS deployment and source-code licensing services. This article is written as a vendor-neutral selection guide and does not rank or recommend any specific product.
