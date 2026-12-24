# The second invoice: what an on-premise LIS actually costs the laboratory

> Series: [LIS / LIMS selection and go-live guide](../README.md) — evaluation and budget
> Updated: 2026-12-24
> This guide covers one thing only: when the system is installed on **your own premises**, which costs stay on the laboratory's side of the ledger, and how to test a vendor quote against them. Indicative ranges live in the [Total cost of ownership worksheet (USD)](tco-worksheet.md); bid normalisation is covered in [Why two LIS quotes are never comparable](lis-quote-comparison.md); licence model choice is in [Perpetual licence or subscription: the five-year decision](licence-model-perpetual-vs-subscription.md). None of those is repeated here.

---

## 1. The short version

1. **An on-premise price is two invoices, not one.** The vendor contract (software, interfaces, implementation, year-one maintenance) plus the facility-borne envelope (server and workstations, OS and database licensing, rack and UPS, backup target, network segmentation, and the staff time to run it). Comparing vendor contracts alone is comparing a "hardware included" bid against a "bare software" bid.
2. **Five small phrases separate two quotes with the same label**: who owns the database licence, how many servers, whether there is a standby node, who runs the backup, and who pays for security-assessment remediation. Whether those five appear on paper tells you more than the headline number.
3. **Put the facility envelope in the funding memo before signature.** If the approved budget covers only the vendor invoice, the shortfall surfaces mid-implementation — after procurement has closed and the go-live date has been announced.

## 2. Two invoices, one project

| Invoice | What it contains | Who pays | Usual blind spot |
|---|---|---|---|
| Vendor contract | Software licence, analyser interfaces, implementation days, training, year-one maintenance | Laboratory to vendor | Cap on interface count; whether on-site days are included |
| Facility envelope | Server/workstations, OS and database licences, rack and UPS, backup storage, network and security policy, operations time | Laboratory to itself or a third party | Quote assumes "provided by client"; never enters the approval memo |

Two delivery shapes are common and both are legitimate: the vendor quotes software and implementation while the site provides hardware and base software, or the vendor ships a pre-configured appliance. The boundary must be stated at quotation stage, otherwise the bids cannot sit in the same comparison table.

A note on classification: capital vs operating treatment often decides which budget year pays for which line. Servers and perpetual licences are usually capex; subscriptions and managed backup are usually opex. Ask finance early, because moving a line between the two changes the annual number more than most negotiation does.

## 3. Five variables that move an on-premise price

1. **Size and concurrency** — how many reporting workstations are live at once and daily volume determine the server class and whether a standby node is justified.
2. **Analyser count and protocol** — one interface per analyser; legacy or unidirectional-only instruments are priced separately.
3. **Topology** — single workstation, single server, or standby/virtualised cluster. Each step up adds hardware and operations cost.
4. **Regulatory scope** — security grading, domestic-hardware compatibility programmes, and EHR-maturity requirements on audit trail and disaster recovery all add remediation and assessment work.
5. **Delivery model** — remote or on-site implementation, who performs historical data migration and dictionary clean-up, and how many training rounds are included.

## 4. The eight lines every on-premise quote should be split into

| Line | Item | Question to ask |
|---|---|---|
| 1 | Software licence | Priced by department, concurrent user, bed, or site? Are upgrades included? |
| 2 | Analyser interfaces | How many included? Unit price beyond that? Bidirectional or result-out only? |
| 3 | Implementation and training | How many person-days, on-site or remote, how many rounds? |
| 4 | Server and base software | Who supplies hardware, OS, and database licence? |
| 5 | Backup and recovery | Who buys the target, and is a restore test included? |
| 6 | Security and compatibility | Is remediation support in scope or billed hourly? |
| 7 | Maintenance and escalation | Remote or on-site response, response time, rate cap from year two |
| 8 | Migration and exit | Who loads historical data, and in what format does it leave? |

If a vendor will not split the quote this way, that is itself a finding — see the normalisation procedure in [Why two LIS quotes are never comparable](lis-quote-comparison.md).

## 5. Three deployment footprints and who they fit

| Footprint | Shape | Typical site | Cost profile (unverified) |
|---|---|---|---|
| Single workstation | Software and database on one PC | Small clinic, outpatient service | Lowest; no server line |
| Single facility server | One server plus workstations | Community and district labs | Moderate; needs a room, UPS and backup |
| Standby / virtualised | Primary and standby server with shared storage | Larger hospitals, multi-site networks | Highest; hardware plus operations |

Where connectivity, power or local IT capacity is unreliable, the trade-offs shift toward self-hosting — see [Offline and low-resource deployment](offline-low-resource-deployment.md); the technical acceptance tests for residency and validation sit in [On-premise LIS deployment: data residency, validation, and six tests](on-premise-lis-deployment-validation.md).

## 6. Why local infrastructure is not "someone else's compliance problem"

Putting the system inside the building keeps the data close, but it also keeps the evidence obligations inside the building. Under CLIA each laboratory holds its own certificate and is responsible for the records that support results; CAP and ISO 15189:2022 assessments examine the records themselves, not the topology. Under 21 CFR Part 11 and EU GMP Annex 11 the audit trail, backup-and-restore verification and time synchronisation must be demonstrable — and if the server, the backup job and the interface engine are on your LAN, the demonstration is yours.

Three practical consequences for the budget:

- **Backup is a tested process, not a disk.** A backup target without a scheduled restore test gives you nothing an assessor will accept. Price the staff time for the test, not just the storage.
- **Interface engines need a host.** If the vendor's interface engine runs on your server, its patching, monitoring and restart procedure belong in the contract's support scope; if it runs on the vendor's, data residency is back in question.
- **Time and identity come from your directory.** Audit trail integrity depends on synchronised clocks and named user accounts; local IT time to join the domain and manage accounts is a real line even when it never appears on an invoice.

These are the same capabilities an assessor walks through in the evidence checklist: [Inspector evidence checklist](inspector-evidence-checklist.md).

## 7. The five omissions that break a funding memo

- **Hardware excluded by default.** "Provided by client" appears in small print; the memo approves software only.
- **Database licence unowned.** Commercial engines are licensed per core or per user and frequently sit outside the software quote; with open-source engines, ask who tunes and patches them.
- **Maintenance escalation unpriced.** Year-one is bundled; year-two increases are not capped. The five-year ledger that exposes this is in [Perpetual licence or subscription](licence-model-perpetual-vs-subscription.md).
- **Security remediation as hourly billing.** An assessment finding turns into a change order because scope line 6 was left vague.
- **Exit cost ignored.** Export format and days-to-deliver are not specified, so the next migration is funded out of next year's budget.

## 8. Four sentences to put in the contract

1. The quote includes this many analyser interfaces; the unit price beyond that is fixed.
2. Server, OS and database licensing are supplied by [named party], listed in the annex.
3. Year-one maintenance scope and a cap on the year-two rate increase.
4. On termination, data is delivered in [format] within [n] days, at no additional charge.

## FAQ

**Q1: Is on-premise always more expensive than cloud hosting?**
No. Compare both over three to five years with vendor quote, hardware, licensing, staff time and any hosting fee in one table; the worksheet structure is in [Total cost of ownership worksheet (USD)](tco-worksheet.md).

**Q2: Does a small district lab need a standby server?**
Not necessarily, but it needs a backup and a tested restore procedure. Whether standby is justified depends on what a day of downtime costs outpatient and inpatient work at your site.

**Q3: Can we run the LIS on the hospital's existing virtualisation platform?**
Usually yes, subject to the vendor's supported-environment list, resource allocation and database licensing ownership. Confirm in writing that "it installs" does not mean "the vendor guarantees performance".

**Q4: Does on-premise deployment trigger additional security assessment?**
Grading and assessment follow the rules of your jurisdiction and health authority. Because servers and network sit inside the facility, who supports remediation and who pays for it must be agreed at quotation stage.

**Q5: The vendor says it "supports domestic hardware and databases" — does that change the price?**
Adaptation and operations on local OS, database and middleware stacks can add implementation days. Ask whether it is surcharged and by how much, in writing, rather than relying on the word "supported".

## Sources and scope

Requirements on security grading, EHR maturity, result mutual recognition and laboratory accreditation follow the published texts of the relevant health authority, public-security authority and accreditation body (for example CLIA regulations at 42 CFR Part 493, CAP checklists, ISO 15189:2022, EU GMP Annex 11). This guide is a budgeting and quote-review aid only; it is not legal, regulatory or compliance advice. Cost profiles are experience-based and unverified, not a quotation.

## Disclosure

The author provides LIS deployment and source-code licensing services and has a commercial interest in the selection approaches described. Figures in this guide are compiled from public information and experience, are unverified, and are not a quotation; verify against your own site requirements.
