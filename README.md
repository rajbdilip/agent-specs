# Agent Spec Kit · 2.0.0

**Start with [a filled Agent Spec for payment retries](08-examples/PAY-102/Agent-Spec.md).** Trace one risk from [the business rule](08-examples/PAY-102/Feature-Spec.md) through [five units of work](08-examples/PAY-102/Work-Units.md) to [business observations](08-examples/PAY-102/Business-Checks.md), [technical challenges](08-examples/PAY-102/Technical-Checks.md) and [the evidence expected on a PR](08-examples/PAY-102/Expected-Evidence.md). A repeated receipt can look correct while the bank accepted two transfers. That is why a separate journal observation matters.

[Full Agent Spec template](04-agent-spec/Agent-Spec.md) · [Full Feature Spec template](03-feature-spec/Feature-Spec.md) · [All 18 examples](08-examples/README.md) · [Seven skills](07-skills/README.md) · [Complete index](00-start-here/Index.md)

## How to use the kit

Extract the whole ZIP before following relative links. Keep the directory structure. Open the Markdown in a viewer or repository. The two workflow diagrams have editable UML text and PNG copies. Nothing needs installing to read or follow the procedures. No bundled scripts, command runner or custom client is required.

1. **Business and BA** · Supply [the original intent](02-business-intent/Intent.md) or an existing BRD. The BA checks if the problem is clear enough to investigate. A missing policy choice goes to its owner.
2. **BA and peer** · Draft one [Feature Spec](03-feature-spec/Feature-Spec.md) from the intent, applicable KB and recorded decisions. A peer challenges examples, exclusions, failure paths and preserved behaviour before FEATURE READY.
3. **Engineer and Technical Feature Owner** · Prepare one [Agent Spec](04-agent-spec/Agent-Spec.md) per bounded assignment. Bind the precise Feature Spec revision. Add repository context, applicable patterns, technical decisions, [work units and dependencies](05-work-decomposition/Standard.md), verification operations and escalation conditions.
4. **Independent reviewer** · Use [the eight readiness gates](07-skills/agent-spec-verification-skill/SKILL.md). At AGENT READY, the plan is sufficiently precise to implement. Separately verify the target environment and any grant before taking action.
5. **Delivery and QA** · Execute only in an authorised environment. Collect [candidate-specific evidence](06-verification/Evidence.md), repeat integrated checks, challenge it independently and give the human reviewer a [short PR brief](06-verification/PR.md). A human decides whether to merge.

**The input to the coding agent is the Agent Spec and the exact sources it incorporates.** The BA retains ownership of business meaning. Avoid a second unmaintained paraphrase. The full forms have 21 feature and 25 agent sections. The [small feature](03-feature-spec/Feature-Spec-Lite.md) and [small agent](04-agent-spec/Agent-Spec-Lite.md) forms keep the same decisions with less writing. Worked examples organise those decisions into readable linked records and use short or extended forms as appropriate.

## Choose your first exercise

| Goal | Start here |
|---|---|
| Use a skill today | [Five guided sessions](00-start-here/First-run.md) |
| Explain the process or move it into Confluence | [Two UML sequences and editable sources](01-operating-model/Workflow.md) · [decision rights](01-operating-model/Roles.md) |
| Fix a small defect | [PAY-101 · wrong payment status](08-examples/PAY-101/Agent-Spec.md) |
| Follow the BA and Engineer loop for a new feature | [PAY-104 · scheduled payment](08-examples/PAY-104/README.md) |
| Design a new service with multiple workstreams | [PAY-106 · daily limits](08-examples/PAY-106/Agent-Spec.md) |
| Coordinate four repositories | [PAY-113 · receipt journey](08-examples/PAY-113/Agent-Spec.md) |
| Inspect the evaluations, failure cases and corrections | [Trial results](09-evaluations/Results.md) · [regression suite](09-evaluations/Suite.md) · [quality review](00-start-here/Quality-review.md) |
| Assess the design choices and plan adoption | [Research and decisions](10-research/Design.md) · [supervised pilot](11-adoption/Pilot.md) |

## Scope of this edition

23 December 2026 · Level 3 specification supplement. The 18 synthetic changes include 91 work units and 216 main verification rows. Four child specifications add 40 locally scoped checks. The examples start with no execution grants. Their readiness notes are answer keys. Their PRs demonstrate a hold with uncollected evidence. Use [the evaluation receipts](09-evaluations/Results.md) to see simulated pass and failure decisions separately.

This edition replaces the previous story-to-agent drafting route for this pilot. It keeps business and engineering ownership separate, adds explicit work decomposition and distinguishes author checks, independent review and actual proof. It can be used alongside the existing Level 3 operator kit. Delivery tools, platform-specific skill installations and live approvals are outside this archive. Templates and instructions reference patterns by role and contract. No agent vendor is required.
