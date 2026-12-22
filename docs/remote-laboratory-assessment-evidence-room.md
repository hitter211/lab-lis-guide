# Remote laboratory assessment readiness: build an evidence room, not a slide deck

> Part of the [LIS / LIMS Selection Guide](../README.md). Last reviewed 2026-12-22.
> This article explains preparation practices, not an entitlement to a remote inspection. The accreditor decides whether remote assessment is permitted, which activities may be observed remotely, and whether a follow-up site visit is required.

---

## 1. The real change is evidence logistics

A remote assessment does not make an accredited laboratory easier to inspect. It changes how evidence is delivered. On site, an inspector can follow a specimen through the laboratory and ask the next person a question. Remotely, the laboratory must retrieve the right record, open the right screen and bring the right person into the call without breaking the clinical workflow.

The most useful mental model is an **evidence room**. It is not a folder of promotional PDFs. It is a controlled set of records, live workflows, responsible people and fallback routes that allows an inspector to move from a requirement to evidence without relying on someone's memory.

Four capabilities matter more than video quality:

1. **Findability:** the requested record can be located quickly.
2. **Reproducibility:** the current workflow can be demonstrated live.
3. **Traceability:** changes, interfaces and access events have an audit trail.
4. **Resilience:** the assessment survives a failed screen share, absent staff member or unavailable system.

## 2. Know the boundary before you prepare

Remote assessment rules belong to the accreditor, not to the LIS vendor. The [College of American Pathologists virtual inspection overview](https://documents.cap.org/documents/Virtual-Inspection-Process-Overview.pdf) describes a CAP option that requires prior approval, eligibility and agreement between the laboratory director and inspection team. It calls for electronic document review and live video observation. The same document notes that initial inspections for CLIA-licensed laboratories using a virtual inspection may require a focused on-site visit when restrictions allow.

For laboratories working under CLIA, the starting point remains [42 CFR Part 493 and the CMS compliance resources](https://www.cms.gov/medicare/health-safety-standards/clinical-laboratory-improvement-amendments-clia/clia-regulations-compliance). A remote CAP process does not replace the underlying CLIA obligations, and state or local requirements can be more stringent.

For ISO 15189-oriented laboratories, the [ISO 15189:2022 catalogue entry](https://www.iso.org/standard/15189) is the authoritative reference for the standard's scope and status. It does not itself promise a remote assessment. Your accreditation body decides the assessment method.

**Practical rule:** obtain written confirmation of scope, platform, document-transfer method, live-observation requirements, recording restrictions and contingency arrangements before building the session plan.

## 3. Build four evidence collections

### 3.1 The identity and order collection

An inspector may ask how a patient, specimen and order remain linked from receipt to reporting. Prepare a small set of de-identified but complete examples. Each example should show the patient identifier, accession number, order source, collection time, receipt time, test selection and any cancellation or recollection.

Do not use a perfect synthetic case that exists only in the reporting module. A complete case should be traceable back to the order and forward to the released result. If the LIS receives orders through HL7 v2 or FHIR, keep the relevant interface evidence with the case.

Useful questions for the rehearsal:

- What prevents two patients from sharing an accession?
- How is a recollected specimen distinguished from the original?
- What happens when an order is cancelled after collection?
- Which system is authoritative for the patient identifier?

### 3.2 The result and authorisation collection

Prepare examples of preliminary, final, corrected and cancelled results. The inspector should be able to see who performed or reviewed the work, when the status changed and why a correction occurred. Reference ranges, units, flags and interpretive comments should be visible in the same evidence chain.

This is where a laboratory information system earns its value. A PDF report proves that a report existed. It does not prove that the correct person authorised it, that the original value was preserved or that a corrected result reached every downstream consumer.

For a corrected result, show the full sequence: original result, correction reason, authorising user, timestamp, downstream notification and any clinical acknowledgement required by local policy.

### 3.3 The interface and exception collection

A successful interface demonstration is not enough. Prepare one controlled example of a failed message, a duplicate message and a delayed message. Show how the exception was detected, who investigated it, how the message was replayed and how duplicate clinical results were prevented.

If FHIR is used, distinguish between **Provenance** and **AuditEvent**. The [HL7 FHIR Provenance resource](https://www.hl7.org/fhir/R5/provenance.html) records context about the origin and lifecycle of a resource. AuditEvent records events as they occur. They are complementary; neither should be presented as a substitute for the other.

A strong evidence pack includes the field mapping, code-system version, interface version, acknowledgement behaviour and the operational record of the exception. "The interface is up" is a monitoring statement, not proof of data integrity.

### 3.4 The quality and access collection

Collect the records that connect system operation to the quality management system: access approvals, role changes, audit reviews, backup and restore tests, downtime records, change control and training. Keep blank forms available as well as completed, de-identified examples.

The CAP virtual inspection overview states that documents shared with inspectors must be de-identified and free of protected health information, and that recording the virtual inspection is prohibited. Treat those as minimum expectations unless your accreditor gives different written instructions.

## 4. Design the live demonstration as a clinical story

Avoid a tour of menus. Choose one complete pathway and narrate it as a clinical story. A useful sequence is:

1. **Order received:** show patient and accession identity, requesting location and requested tests.
2. **Specimen accepted:** show receipt, condition, rejection criteria and any recollection.
3. **Analyser result returned:** show instrument identity, coding, units, flags and interface status.
4. **Result reviewed:** show technical validation, autoverification rules where used, and manual review exceptions.
5. **Report released:** show authorisation, report version and delivery to the clinical system.
6. **Correction or exception handled:** show audit trail, downstream update and closure.

Assign a driver, a clinical narrator and a technical responder. The driver controls the screen. The narrator explains the clinical workflow. The technical responder handles logs, interface questions and access problems. One person should not do all three while also managing the meeting.

## 5. Rehearse the failure modes, not just the script

Run four short rehearsals.

**Network rehearsal:** use the actual room, network, camera, microphone and conferencing platform. Test screen sharing and remote document access. Confirm that the backup host can take over.

**Permission rehearsal:** use the accounts that will be used on the day. Verify that inspectors can see the necessary evidence through controlled sharing without giving the laboratory unrestricted access or exposing unrelated records.

**Question rehearsal:** ask someone outside the project team to interrupt with realistic questions. Why was this result corrected? Who changed the reference range? How do you know the duplicate message did not create a duplicate report? What happens when the analyser connection fails?

**Contingency rehearsal:** decide what happens if the LIS is unavailable. Do not fake a live workflow. Switch to the approved downtime evidence, explain the downtime procedure and show how records were reconciled after recovery.

The [offline and low-resource deployment guide](offline-low-resource-deployment.md) and the [downtime disaster-recovery guide](lis-downtime-disaster-recovery.md) provide useful background for that contingency.

## 6. A two-week preparation plan

### Days 1-3: confirm the rules

Obtain the accreditor's instructions. Confirm the assessment scope, eligible activities, live-observation expectations, approved platform, document-transfer mechanism, retention rules and recording restrictions. Name one laboratory coordinator and one technical coordinator.

### Days 4-7: assemble the evidence room

Create an index with four columns: requirement or topic, evidence location, responsible person and backup person. Use controlled links rather than email attachments. Test every link with an external or read-only account.

### Days 8-10: validate the examples

Check that every de-identified case is internally consistent. Match the order, specimen, analyser result, report version and interface evidence. Remove contradictions before an inspector finds them.

### Days 11-12: run the live rehearsal

Perform the six-step clinical story. Record the questions that could not be answered immediately. Fix access, evidence and staffing gaps rather than polishing the slides.

### Days 13-14: freeze and brief

Freeze the evidence index, confirm the roster, test the backup route and brief all participants on confidentiality. Keep a short change log so late replacements are traceable.

## 7. Common mistakes

- **Using recordings as proof of current operation.** They cannot answer questions about today's version, permissions or data.
- **Sharing a document dump.** Volume is not findability. An indexed evidence room is better.
- **Giving every participant an administrator account.** This creates privacy and audit problems.
- **Demonstrating only the happy path.** Inspectors need to see how exceptions are detected and closed.
- **Forgetting the clinical consumer.** A report is not fully demonstrated until its receipt or use downstream is addressed.
- **Treating remote assessment as a vendor task.** The accreditor assesses the laboratory. The vendor may support evidence retrieval, but laboratory leadership owns the process.

## 8. Five frequently asked questions

**Is a remote assessment easier than an on-site inspection?** Not inherently. It reduces travel but increases the importance of retrieval, permissions, staffing and contingency planning.

**Can we choose a fully remote inspection?** Only if the accreditor permits it for your laboratory and scope. CAP's documented virtual option, for example, requires prior approval and eligibility. Do not assume that an ISO 15189 or CLIA obligation automatically includes a remote option.

**What should we do with patient information?** Use de-identified evidence and the minimum necessary access. Follow the accreditor's transfer and confidentiality instructions. Do not send protected health information through an unapproved channel.

**Do we need a separate demonstration system?** Sometimes. If the production system cannot support safe, controlled demonstration, a validated test environment may help. However, the laboratory must be able to explain how the test environment represents production and which differences remain.

**What if the connection fails?** Pause, notify the inspection team and switch to the agreed contingency. Preserve the assessment record. Never conceal an outage or substitute an unverified screenshot as live evidence.

## 9. The acceptance test

A laboratory is ready when an inspector can choose a topic at random and the team can produce the relevant record, explain the workflow, identify the responsible role and show the exception path without searching through email threads.

That is the difference between a polished remote meeting and a defensible remote assessment.

---

> **Disclosure:** The author provides laboratory information system deployment, source-code licensing and white-label services. This guide is practical preparation advice, not legal advice, an accreditation decision or a promise of inspection outcome. Verify current requirements with your accreditor and regulator.
