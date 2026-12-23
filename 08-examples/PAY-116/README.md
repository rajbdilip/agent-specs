# PAY-116 · Confirm an Android payment and recover a lost result

Product route · M · 5 work units · 6 business and 8 technical checks. All records are synthetic, including decisions and expected proof. The documents illustrate one assignment. I1 is the request, I2 the decisions, K1 the sources, F1 the feature, A1 the delivery input, D1 the unit plan, B1 and T2 the two test sets and E1 the proof index. Any r-number is the underlying exercise source revision. No live access or test results.

**Risk to investigate** · A customer seeing Confirm again after a lost reply could start a second payment. Marking an accepted but processing transfer as completed could also cause the merchant to release goods prematurely.

Start at [Agent Spec](Agent-Spec.md) for a delivery rehearsal. For the BA walkthrough start at the original request. Check the [dependency map](Work-Units.md) before selecting a unit.

| Step | Material |
|---|---|
| Intake | [Business Intent](Business-Intent.md) · [Intent Review](Intent-Review.md) · [Clarifications](Clarifications.md) · [Knowledge Base](Knowledge-Base.md) |
| Business agreement | [Feature Spec](Feature-Spec.md) · [Feature Review](Feature-Review.md) |
| Engineering | [Technical Context](Technical-Context.md) · [Agent Spec](Agent-Spec.md) · [Work Units](Work-Units.md) |
| Verification | [Business Checks](Business-Checks.md) · [Technical Checks](Technical-Checks.md) · [Readiness](Readiness.md) |
| Reviewer handoff | [Expected Evidence](Expected-Evidence.md) · [Sample PR](Sample-PR.md) |

[All scenarios](../README.md) · [Shared exercise rules](../../06-verification/Delivery.md)
