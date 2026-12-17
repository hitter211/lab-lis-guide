# Writing a Vendor-Neutral LIS Tender Specification: Testable Requirements Without Locking the Field

> Series: [LIS / LIMS Selection Guide for Small & Mid-Size Laboratories](../README.md) | Procurement
> Updated: 2026-12-17

Most bad LIS purchases are decided before any vendor walks in the door — by the way the tender specification was written. A specification copied from one product's brochure quietly excludes every competitor and gives the incumbent a free pass. A specification full of "fast, stable, feature-rich" gives every bidder a free pass and leaves you with nothing to enforce at acceptance.

This guide is about **writing the specification itself**: how to structure it, how to phrase each line so it can be tested, and which common patterns turn a competitive tender into a foregone conclusion. It is deliberately different from a vendor scorecard (how to score bids), a shortlist method (how to narrow the field), or a clause-to-test mapping for ISO 15189. Those are downstream of the document you are about to write.

## 1. A specification is a contract annex, not a feature list

Three habits make specifications useless:

1. **Describing what a product has instead of what your lab must achieve.** "Supports bidirectional instrument communication" is a feature. "At least 10 of our 12 chemistry analysers achieve bidirectional barcode identification and result return" is a requirement.
2. **No pass/fail method.** If you cannot state how compliance will be demonstrated, acceptance becomes a negotiation conducted after the money is spent.
3. **Smuggling in a selection decision.** Copying one vendor's unique parameters into the spec is de facto selection. The tender becomes theatre, and in many jurisdictions it is also unlawful.

Write the specification as what it will become: a binding annex to the contract. The goal is not to write down everything you might want. It is to let several qualified suppliers compete on the same verifiable set of requirements — and to make sure the winner can actually deliver what was promised.

## 2. Seven blocks, each with three columns

A workable specification has a predictable skeleton. For every block, write three columns: **requirement / verification method / mandatory or desirable**.

| Block | What goes in it | Typical omission |
|---|---|---|
| Business context | Daily specimen volume, test menu, sites, peak concurrent users | No volume figures, so performance targets have no baseline |
| Functional | Accessioning, results, reports, QC, critical values, access control | Module names with no scenario behind them |
| Interfaces | Scope of EHR, analyser, payer and public-health connections | Who changes what, and the ceiling on interface count |
| Data | Raw result retention, audit of corrections, export format | Data ownership and exit-export obligation |
| Performance | Report turnaround, concurrency, query response | No test environment, so numbers cannot be reproduced |
| Service | Implementation timeline, training, maintenance cap, response time | Year-two and later costs |
| Regulatory fit | Accreditation and security capabilities the system must support | Claims that the software is "certified" |

Fill the business-context block first. Without a baseline such as "800 specimens per day, six sites, 60 peak concurrent users," every performance and interface number that follows is untestable, and bidders will answer with vague assurances.

## 3. Make every line testable

The formula for a testable line is: **scenario + action + threshold + verification method**, followed by a statement of what counts as failure.

- Weak: The system responds quickly.
  Testable: Under 60 concurrent workstations querying three months of historical reports, a single query returns within 3 seconds. On 20 sampled queries on site, more than two breaches of 3 seconds counts as failure.
- Weak: Corrected results are audited.
  Testable: Every correction to a released result must preserve the original value, author, time and reason, with previous versions retrievable. On site, correct one released result and attempt to retrieve the original; if it cannot be retrieved, that counts as failure.

Both examples can be reproduced on site. A requirement with no verification method hands control of acceptance to the supplier's good will.

## 4. Six exclusionary patterns to avoid

These patterns range from "will be challenged" to "will void the tender." The common signal is: only one supplier can satisfy the line, and there is no defensible business reason.

| Exclusionary pattern | Why it is a problem | Neutral rewrite |
|---|---|---|
| Naming a brand or model | Directly locks the field | Specify the interface protocol and the capability, not the brand |
| Copying a product's unique parameter | Effectively custom-built for one bidder | Restate as a generic capability |
| Irrelevant qualification thresholds | No causal link to delivering the contract | Keep only what is proportionate to project scale |
| Requiring a local branch office | Discriminates against out-of-area suppliers | Require a response-time commitment instead |
| Inflated performance thresholds | Exceeds actual workload | Set thresholds from your own specimen volume |
| Mandating one database or middleware | Excludes legitimate alternatives | Require compatibility and adaptation evidence |

Proportionate high requirements are not the same as exclusion. Requiring capability appropriate to your scale, or verifiable relevant experience, is legitimate. The test is whether you can state a business reason for every line. In many markets this is also a legal obligation: public procurement rules generally require full and open competition and non-discrimination — check the current official text in your jurisdiction (for example, US federal acquisition rules or EU public procurement directives). This guide is not legal advice.

Once the specification is written, scoring it consistently is the next step — see the [RFP vendor scorecard](rfp-scorecard.md). If you are still deciding whether a defensible ranking is even possible, see [Why There Is No Definitive LIS Vendor Ranking](lis-vendor-shortlist-without-rankings.md).

## 5. Regulatory wording: what you may and may not ask

This is where specifications most often contain disqualifying language. Three rules:

- **Never ask for a "certified LIS."** CLIA certifies laboratories, CAP accredits laboratories, and ISO 15189 accreditation attaches to laboratories — not software. Ask instead what records and controls the system can produce so the laboratory can meet its obligations, and require verification against the accrediting body's public register. To turn clauses into testable acceptance items, see [From clause to acceptance test](iso15189-lis-requirement-spec.md).
- **Ask for evidence, not adjectives.** For interoperability, require a local-code-to-LOINC mapping table you can keep, conformance statements for the exact HL7 v2 version, sample ORU/ORM messages, and a working FHIR R4 sandbox with capability statement. "FHIR-ready" on a slide is not evidence. The concrete checklist is in [Interoperability checklist](interoperability-checklist.md).
- **Separate the lab's obligations from the vendor's deliverables.** Validation, data residency, and business-continuity records are shared work. State who authors, who reviews and who signs each artefact. Negotiating that split after signature is where projects go wrong — see [Negotiating the LIS contract](lis-contract-negotiation-acceptance.md).

The common thread across all three: describe a capability, attach a verification method, and make no certification promise on behalf of the software.

## 6. Three recurring mistakes

1. **Specifying above your budget.** Writing tertiary-centre, high-throughput requirements into a district-hospital tender drives bids up, then ends in cancellation or overrun. Fix the budget band before writing the performance block.
2. **Leaving interface scope vague.** "Includes EHR interface" is not a scope. State how many, who changes what on each side, and the unit price beyond the included count.
3. **Omitting an exit clause.** Require a documented structured-export format, migration assistance, and delivery of interface documentation or source escrow where relevant. Without it, every future change of supplier is hostage to the incumbent.

## FAQ

**Q1: Can I name a specific brand in the tender?**
No. Where compatibility with a specific instrument matters, describe the protocol and add "or equivalent capability," so alternative products can qualify.

**Q2: Is a more detailed specification always better?**
No. Detail that cannot be reproduced, or that only one bidder can meet, creates the very problem detail is meant to solve. The test is verifiable, proportionate and open to equivalent alternatives.

**Q3: How should I set performance numbers?**
Derive them from your own workload — specimen count, concurrency and report volume — and require bidders to reproduce them in the same test environment. Do not copy numbers from another hospital's tender.

**Q4: A vendor says "fully compliant." Is that reliable?**
No. Require a verification method and supporting evidence for each line, turning "compliant" into an on-site action.

**Q5: How do I self-check for exclusionary wording?**
Ask two questions of every line: "Could only one supplier satisfy this?" and "Can I state the business reason?" If either cannot be answered, rewrite it.

## Disclosure

The author provides LIS deployment and source-code licensing services and therefore has a commercial interest in the procurement directions described here. Verify against your own situation and the current official rules before making a procurement decision. Any third-party figures are labelled as not independently verified; this article cites no market-share or ranking data.
