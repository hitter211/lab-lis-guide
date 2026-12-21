# Mandatory vs Optional Requirements: What Happens When a Required Element Is Missing

> Updated 2026-12-21 ｜ Part of the [Laboratory Information System guide](../README.md)
> Frameworks referenced: CLIA (42 CFR 493), CAP accreditation checklists, ISO 15189:2022, and EHR maturity programs (HIMSS EMRAM / ONC HTI-1). This is an operational explainer, not legal advice. Always confirm against the current standard and your accreditor's published rules.

---

## 1. The question this answers

A laboratory has finished a gap analysis and found one requirement it cannot meet. Someone asks: "Can we just not submit that one and still pass?"

The answer depends entirely on which kind of requirement it is. Accreditation and maturity programs almost always contain two classes of criteria, and confusing them is one of the most expensive mistakes a lab can make. This guide explains the difference, the consequences of a missing mandatory element, and a four-step path to decide what to do next.

## 2. Two kinds of criteria

| | Mandatory ("must-pass") | Optional / selective ("scored") |
|---|---|---|
| Meaning | A required element of the level or scope claimed | Chosen to reflect the lab's size, scope, or specialty |
| Can you omit it? | Generally no | Yes, within the program's rules |
| Weight in the decision | Often a pass/fail gate | Contributes to the score |
| Example | CLIA specimen identity and result reporting; patient result availability at the point of care | A specialty module the lab does not perform |

In a maturity program the same split exists: some stages define a set of required capabilities that must be demonstrated, plus a broader set from which a lab selects evidence. In ISO 15189:2022, requirements are written as "shall" clauses; the way a laboratory satisfies them can vary, but the requirement itself does not disappear because it is inconvenient.

The practical rule: **before debating consequences, identify which class the item belongs to** in the official list for your program and year. An item you assumed was optional is frequently mandatory.

## 3. What actually happens when a mandatory element is missing

The consequences arrive in three layers, and they compound.

**Layer one — the gate fails.** When a mandatory element is absent or unverifiable, the associated level or scope is usually not awarded. This is different from losing points. A high score elsewhere does not reliably compensate for a failed gate, because the two are calculated separately in most programs.

**Layer two — the cycle resets.** Accreditation and maturity assessments run on fixed cycles. A failed element typically means remediation and a re-assessment in a later window, not a same-day fix. The cost is not only the remediation work; it is also maintaining records and systems in a ready state through the waiting period.

**Layer three — downstream eligibility.** Higher levels build on lower ones. A lab that cannot close a required element at the current level cannot credibly claim the next. In regulated settings, unresolved mandatory findings can also affect the lab's license to operate or its ability to bill, depending on jurisdiction and the nature of the finding.

In short: a mandatory element is not a "we will fix it later" item. Treating it as optional is effectively choosing to defer the whole assessment.

## 4. Where labs and LIS teams get caught

Three patterns recur in the laboratory information system layer:

1. **Result not available at the point of care.** Results remain viewable only in a separate LIS client rather than integrated into the ordering system. In many frameworks this is a hard gate, not a minor gap.
2. **History not retrievable.** A lab cannot produce results across the required retrospective window or across care settings. The capability may exist, but if it cannot be demonstrated on demand during review, it is treated as absent.
3. **Identity and coding mismatch.** The same test carries different codes in the LIS and the ordering system, so the result cannot be reliably linked to the request. This usually traces to terminology mapping, not to a missing feature.

All three share a property: they are engineering and data problems, not a matter of buying a different product. That is why they are best caught in a pre-assessment gap analysis, while there is still time to fix interfaces and dictionaries.

## 5. A four-step decision path

If you already know an element is missing, work through these steps before changing any system:

| Step | Action | Decision point |
|---|---|---|
| 1 Classify | Locate the item in the official list and confirm mandatory vs optional | The published list decides, not recollection |
| 2 Diagnose | Separate missing function, unbuilt interface, and unfinished data accumulation | The three causes differ by an order of magnitude in cost |
| 3 Decide | Fix and schedule; or, if not fixable, choose a lower scope or a later cycle | Check the assessment window first |
| 4 Record | Keep a record of every remediation and self-check for the next cycle | The evidence trail survives staff and vendor changes |

Step 1 is the one that changes outcomes. Many teams discover late that an item they treated as optional was in fact a required gate.

## 6. Three common misconceptions

- **"A mature product satisfies mandatory items automatically."** The product is a platform. Whether a requirement is met depends on interfaces, dictionaries, and retained data, not on the number of modules licensed.
- **"Let us apply now and fix it if we fail."** Failure costs a cycle and a remediation budget; it is not a low-risk trial.
- **"Mandatory items are the same as our checklist findings."** A checklist finding is a specific observation; a mandatory requirement is a class in the assessment scheme. They overlap but are not identical.

## 7. FAQ

**Q1: If a mandatory element is missing, are we barred from applying at all?**
A: It depends on the program and the year. In most frameworks a failed mandatory element prevents the level or scope from being awarded; whether it blocks registration is a separate rule in the assessment notice. Confirm in writing with the accreditor before the deadline.

**Q2: Can a high score on optional items offset a failed mandatory item?**
A: Generally no. Mandatory gates and scored sections are calculated separately. Check the program's scoring rules for the exact method; do not assume they are combined.

**Q3: What should the LIS team prepare for a required result-availability element?**
A: Result data delivered through an interface into the ordering system, a retrievable history across the required window and care settings, reference ranges and abnormal flags visible, and test-level explanations linked to the request. See the stage-gate evidence guide for the full checklist.

**Q4: We found the gap just before the deadline. What now?**
A: First judge whether the interface and dictionary work can be completed before the window closes. If not, evaluate a reduced scope or a later cycle rather than submitting a known failure.

**Q5: Where do the official rules live?**
A: For CLIA, 42 CFR 493 on the eCFR site; for CAP, the current checklists; for ISO 15189:2022, the standard itself; and for maturity programs, the program's published standards and assessment notice. Your accreditor's current documents always win over any summary.

## Further reading

- [EHR maturity stages: a stage-gate evidence checklist for the LIS](ehr-maturity-stage-gate-evidence.md)
- [What an EMR maturity program actually pays for](emr-maturity-investment.md)
- [From clause to acceptance test: specifying a LIS that supports ISO 15189](iso15189-lis-requirement-spec.md)
- [Inspector evidence checklist](inspector-evidence-checklist.md)
- [Regulatory map — US, EU/UK, ISO 15189 world](regulatory-map.md)

---

**Disclosure**: The author provides LIS deployment and source-code licensing services. This is an operational explainer; authoritative requirements are those published by the relevant standards body and regulator for your jurisdiction and assessment cycle.
