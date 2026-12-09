# Perpetual Licence or Subscription for a LIS? The Five-Year Decision, Not the First Invoice

> Updated 2026-12-09 · Part of the [Laboratory LIS Selection and Go-Live Guide](../README.md)
> The [TCO worksheet](tco-worksheet.md) gives you the line items and the [quote-comparison guide](lis-quote-comparison.md) normalises two bids. This article answers one narrower question: **given the same features, is a perpetual licence cheaper than a subscription over the life of the system?**

---

## 1. The claim, and why the first invoice misleads

A perpetual licence and a subscription look comparable on year one and diverge sharply afterwards. "Buy it for $30k" and "rent it for $6k a year" both read as $30k over five years — until you add maintenance to the first and price escalation to the second. The only comparison that means anything is a **five-year cash-flow table that also carries the exit cost and the re-validation cost**, because those are the lines that decide which model actually costs less.

This is not a pricing article. It is a decision procedure. The model that is right for a 40-bed private clinic fighting to keep its CLIA certificate is usually the wrong model for a national referral network.

## 2. Three models hiding under two names

"Perpetual" and "subscription" are labels; the contracts under them are three:

| Model | Payment shape | Who owns the licence | What happens when you stop paying |
|---|---|---|---|
| **True perpetual** | One-time, permanent licence | You | System runs; upgrades and support are billed separately |
| **Perpetual + maintenance** | One-time + 15–20% of contract value per year | You | No maintenance means no upgrades and no vendor support — you self-support |
| **Subscription (SaaS or hosted)** | Recurring, includes maintenance and upgrades | Vendor | Access ends; data export is per contract |

Most quotes described as "perpetual" are the second row. The licence is bought; the maintenance is rented forever. Ask one question before comparing anything: **"Is this figure once, or does it recur every year?"** A surprising number of procurement disputes start with this unanswered.

## 3. The five-year ledger

Put both models on one timeline and the divergence becomes arithmetic rather than opinion (structure shown, not a quote):

| Cost line | Perpetual + maintenance | Subscription |
|---|---|---|
| Year 1 | Licence + implementation | First-year subscription + implementation |
| Years 2–5 | Annual maintenance (15–20% of contract) | Annual subscription, often indexed upward |
| Major-version upgrades | Usually a separate charge | Typically included |
| Data export | One-time; negotiate it into the contract | May be charged per record or per export on exit |
| Validation (URS → IQ/OQ/PQ) | You author it, once | You author it, again on each platform change |

Note the last two rows. They are where the models stop being about licence fees and start being about **who bears the cost of leaving**. A subscription that is 20% cheaper per year can still lose on a five-year basis if its exit export is priced punitively and the re-validation is triggered by a forced platform migration.

A defensible rule of thumb, not a universal truth:

- **Stable institution, horizon of five years or more** → perpetual + maintenance usually totals less.
- **Uncertain horizon, or the system may be replaced within two to three years** → the subscription's flexibility is worth more than the discount it forgoes.
- **An organisation that changes platforms often** → subscription can be cheaper, because each exit avoids a stranded licence.

## 4. Four situations, four answers

**Public hospital, accreditation pending, data cannot leave the facility.** Perpetual, on-premise. An assessor wants records you can produce on demand and data that stays in the building; a subscription that stops working the day a payment is late is an unacceptable operational risk. See [On-premise LIS deployment](on-premise-lis-deployment-validation.md) for the residency and validation tests.

**Small private clinic, tight capital, no in-house IT.** Subscription, most of the time. You avoid servers, backups and patching; the vendor carries operations. This only holds if the contract nails data ownership and export — see §6.

**EHR vendor or regional integrator building a branded product.** Perpetual source licence — but the deciding question is not licence-versus-subscription, it is **can your team maintain the source**. If it cannot, a source dump becomes a failed implementation; white-label with the vendor carrying delivery is the safer structure.

**Multi-site network with intermittent connectivity.** On-premise subscription or perpetual both work; the binding constraint is offline operation, not the payment model. If the WAN can drop, the deployment topology decides the contract, not the other way round.

## 5. The hidden lines that break the arithmetic

Four costs sit outside the headline figure and routinely get omitted:

1. **Escalation clauses.** A subscription frequently carries "annual adjustment per vendor list price," and list price rises. Cap the increase or lock it for three years.
2. **Exit / export cost.** On termination, some vendors charge per record or deliver only PDFs. The contract must specify **full structured export including code mappings**, the format, the deadline, and a cost ceiling.
3. **Re-validation cost.** Moving platforms re-triggers installation, operational and performance qualification. Under [CLIA](https://www.ecfr.gov/current/title-42/chapter-I/subchapter-G/part-493) the laboratory director owns the performance specification regardless of hosting model — that labour can exceed a year's subscription.
4. **Interface and implementation sunk cost.** Analyser interfaces and EHR mappings travel with the system; each migration repays them. The longer you stay, the thinner a perpetual licence amortises this line.

## 6. Five clauses that decide which model wins

Whichever model you pick, the ledger does not balance without these written down:

1. **Nature of the grant** — perpetual or term; does the system still run if the relationship ends?
2. **What maintenance/subscription includes** — upgrades, support hours, response-time commitments, itemised.
3. **Escalation mechanism** — annual cap, or a locked period.
4. **Data export** — format, completeness (including LOINC and local-code mappings), cost, deadline.
5. **Exit and escrow** — full data on termination, and whether source escrow exists if the vendor stops maintaining the product.

These map onto the exit-clause questions in the [RFP scorecard](rfp-scorecard.md); a vendor that cannot answer clause 4 in one sentence is telling you something about clause 5.

## 7. Applying it to the regulatory frame

The payment model is not a compliance variable — no accreditation body cares whether you bought or rent the software. But the model constrains the **evidence you can keep**. Under [ISO 15189:2022](https://www.iso.org/standard/76677.html), information-management and record-control requirements assume the laboratory can retrieve records for the retention period; a subscription whose export is incomplete on exit undermines that. CAP inspectors ask for the same artefacts in the room. A perpetual licence with local data removes one failure mode; a well-drafted subscription with guaranteed export removes it too — the contract, not the model, is what protects you.

Result exchange is the other constant. Whether perpetual or subscription, the system must carry LOINC mapping and HL7 v2 / FHIR R4 conformance; see the [interoperability checklist](interoperability-checklist.md). A cheaper subscription that cannot export its LOINC table is more expensive than it looks.

## 8. Frequently asked questions

**Q1: If I buy a perpetual licence, do I still pay every year?**
Usually yes — maintenance is typically 15–20% of contract value annually. Below 10% often signals reduced service. Perpetual is not a one-time cost; budget the maintenance line from day one.

**Q2: If I stop a subscription, do I get my data back?**
Only as far as the contract says. Lock in "full structured export including code mappings, with format, deadline and cost ceiling" at signature. Without it, the day you stop paying is the day you lose leverage.

**Q3: How do I estimate the five-year total quickly?**
Perpetual ≈ licence + five years of maintenance + one-time implementation. Subscription ≈ five years of fees + implementation. Add export cost and possible re-validation to both before comparing.

**Q4: Can a small lab avoid being locked in by a subscription?**
Partly — cap escalation, mandate export, and write an exit clause. A subscription that refuses all three is worse than a perpetual licence you can at least keep running.

**Q5: Are the "$X per year" figures online reliable?**
Treat them as **unverified marketing claims** until you know what they include, for which year, and in which market. They usually exclude interfaces, implementation and validation. This article deliberately cites no such number.

---

## Related reading

- [Total cost of ownership worksheet (USD)](tco-worksheet.md) — the line items behind the five-year ledger
- [Why two LIS quotes are never comparable](lis-quote-comparison.md) — normalise two bids before comparing models
- [Negotiating the LIS contract: levers, payment milestones, acceptance](lis-contract-negotiation-acceptance.md) — turning model choice into contract terms
- [On-premise LIS deployment: data residency, validation, six tests](on-premise-lis-deployment-validation.md) — the deployment decision that often precedes this one
- [RFP vendor scorecard (100 points)](rfp-scorecard.md) — where the exit clause is scored

---

**Disclosure:** The author provides LIS deployment and source-code licensing, and therefore has a commercial interest in both perpetual and subscription models. Cost structures here come from project experience and are industry observation, not a quotation or legal advice. Rates and terms are governed by the written contract and the current official texts.
