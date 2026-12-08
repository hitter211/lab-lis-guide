# On-Premise LIS Deployment: Data Residency, Validation, and Six Tests Before Go-Live

> Updated 2026-12-08 · Part of the [Laboratory LIS Selection and Go-Live Guide](../README.md)
> This article covers deployment topology and pre-go-live verification. For degraded-mode operations during an outage, see [LIS Downtime and Disaster Recovery](lis-downtime-disaster-recovery.md).

---

## 1. The claim and the test

"On-premise" is one of the most elastic words in laboratory software sales. It can mean the application runs on your server with a database in your rack. It can mean the application runs on your server while a vendor cloud keeps a replica "for support purposes." It can also mean nothing more than a DNS record pointing your hospital's subdomain at the vendor's tenancy.

There is only one test that settles it: **disconnect the site from the internet and run a specimen end to end** — order, instrument result, review, verification, report release. If the loop completes, the deployment is on-premise in the sense that matters. If it stalls at login, at license validation, or at report rendering, you have a local entry point, not a local system.

Being on-premise is not a virtue by itself. It is the intersection of three constraints that most accredited laboratories actually carry: data cannot leave the facility, the bench cannot stop when the WAN stops, and the inspector must be able to see evidence on demand. When all three apply, on-premise is the only architecture that satisfies them at once.

## 2. Three shapes that share one label

| Shape | Application | Data | Behaviour with no WAN |
|---|---|---|---|
| True on-premise | Facility server or VM | Facility database | Full workflow |
| Partial | Facility | Facility primary, vendor replica | Read-only or degraded |
| Nominal | Vendor tenancy | Vendor tenancy | Unusable |

Three questions separate them, and none of them require reading a marketing page:

1. Which host and which subnet holds the production database instance?
2. Does license validation require egress, how often, and what happens on failure?
3. Has any specimen data — results, report PDFs, audit logs, or exports — ever left the facility?

The third question is where conversations get vague. Report archiving, remote support tunnels, "encrypted backup to our cloud," and ad-hoc exports during troubleshooting are all egress paths. A vendor with a genuinely local architecture answers in one sentence. A vendor with a hosted product dressed in local clothing tends to answer in four.

## 3. Four topologies and who they suit

**Single workstation.** One machine hosts database and application. Adequate for a low-volume clinic laboratory. It is also a single point of failure, and it will not satisfy backup expectations under [CLIA](https://www.ecfr.gov/current/title-42/chapter-I/subchapter-G/part-493) record retention or ISO 15189 without a cold standby.

**Physical server pair.** The most common hospital shape: database and application split across two hosts, UPS on both, local backup target. This is the reference topology for a laboratory preparing for [CAP](https://www.cap.org/) inspection or ISO 15189 accreditation.

**Facility virtualization.** LIS shares a hypervisor estate with other hospital systems. Snapshots and live migration are convenient, but do not co-locate the database and the reporting service on one host — they will contend for I/O precisely during the morning run.

**Private cloud inside the facility.** Appropriate for multi-site groups and referral networks where several laboratories share one instance. It works only when the inter-site link is dimensioned for peak load; otherwise verification queues back up at the busiest hour. The specimen routing implications are covered in [Rural Hospital LIS and Referral Networks](rural-hospital-lis-referral-network.md).

The ordering that prevents wasted budget: **decide the offline requirement first, size concurrency second, choose hardware last.** Reversed, money goes into specifications nobody exercises.

## 4. Where the interface engine sits

On-premise raises a design question that hosted deployments hide: where does HL7 v2 messaging and FHIR exchange terminate?

Two workable patterns exist. Terminating inside the LIS keeps the instrument and ADT feeds local, at the cost of making the LIS responsible for queueing and replay. Terminating in a separate engine keeps the LIS simpler and gives you one place to observe message failures, at the cost of another component to validate and patch. Either is defensible; having no explicit answer is not. If the analyzer feed and the report feed traverse the same unmonitored queue, a silent interface failure will look exactly like a quiet morning.

Whichever pattern you choose, the interface inventory should be a document, not tribal knowledge. [The Interoperability Checklist](interoperability-checklist.md) provides the field list to work from.

## 5. Validation obligation does not move to the vendor

A hosted product invites the assumption that the vendor validates on your behalf. Under CLIA, the laboratory director owns the performance specification for the tests it reports, and that responsibility does not transfer with the hosting model. Moving to on-premise does not create new obligations, but it does remove the vendor's environment from the excuse list.

What changes concretely is that you can now validate things you could not previously observe: database-level audit trails, backup restoration on your own hardware, and behaviour when the network drops. Use that access. A validation file that records only "vendor confirmed" is weak evidence; one that records your own executed tests, with dates and results, is what an inspector reads.

For the mapping between regulatory frameworks and the evidence each expects, see [The Regulatory Map for LIS](regulatory-map.md) and [Inspector Evidence Checklist](inspector-evidence-checklist.md).

## 6. Six tests before you sign

Run these against the production instance, not a demo, and record the outcome of each:

1. **Offline full loop.** Pull the uplink, run a specimen including a critical-value notification, and confirm the report releases. Note the exact point of failure if it does not.
2. **Analyzer bidirectionality.** For each instrument, send an order and receive a result that lands on the correct order. Unidirectional-only feeds should be documented as such.
3. **Audit export.** Modify a result, then export the complete operation chain for that specimen, including user, timestamp, and prior value.
4. **Backup restoration.** Delete a test database and restore it from the most recent backup. Time the restoration; that number is your real recovery objective.
5. **Peak concurrency.** Drive logins and verifications at 1.5x the observed morning peak and watch verification queue latency, not CPU graphs.
6. **Privilege probe.** Attempt cross-department access with a low-privilege account. Rejection should be logged, not merely blocked.

Test 4 is the one most often skipped and most often needed. A backup that has never been restored is an assumption.

## 7. What on-premise adds to the contract

Three clauses repay their drafting time:

- **Offline duration.** A stated period during which license validation failure does not block reporting, with the failure behaviour described.
- **Escrow.** If the vendor is the sole source of the schema and the application, source or schema escrow protects you against discontinuation. Openness of the data model is a separate topic covered in [The Open Source LIS Landscape](open-source-lis-landscape.md).
- **Exit deliverable.** A defined export: results, audit logs, dictionaries, and report templates, in a documented format, produced on request.

These belong in the requirements document rather than the negotiation stage. [The RFP Scorecard](rfp-scorecard.md) has a section for each.

## 8. Frequently asked questions

**Does on-premise require dedicated hardware?**
No. A single industrial PC plus an external backup target can start a small laboratory, provided a cold standby and a documented restoration drill exist. Without the drill, the topology fails the availability question regardless of hardware.

**The vendor insists on a cloud connection for support. Is that disqualifying?**
Not by itself. What matters is the behaviour when the connection is unavailable: reporting must continue, and the offline window should be contractual rather than verbal.

**Can several sites share one instance?**
Yes, with a link budget. Measure verification latency across sites at peak before committing; if cross-site verification is perceptibly slow, deploy per site and synchronize.

**How do we handle upgrades without a vendor-managed window?**
Agree a change window, a rollback procedure, and a pre-upgrade backup that has been restoration-tested. Treat every upgrade as a small validation event with a dated record.

**Does on-premise change our ISO 15189 position?**
It changes what you can demonstrate, not what is required. Locally hosted systems make audit trails and restoration directly observable, which usually strengthens the evidence file.

## 9. Three things this week

1. Ask the three discriminating questions in writing and keep the replies.
2. Build the six-test sheet with a status column per test, and schedule the two you can run now.
3. Draft the offline-duration and exit-deliverable clauses while the requirements document is still open.

---

> Disclosure: the author provides LIS deployment and source-code licensing services. Regulatory references point to official sources; verify current text before relying on it. Third-party figures cited anywhere in this repository are unverified unless stated otherwise.
