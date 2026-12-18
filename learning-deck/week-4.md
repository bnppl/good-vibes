---
title: "04 · Choose your workflow"
parent: Learning Deck
nav_order: 4
last_updated: '2026-12-18'
---

# 04 · Choose your workflow

**How much automation earns its keep?** Use your results to choose a workflow you can defend.

Four quick ideas · around 30 seconds each · optional deeper reading.

[All decks](index.md) · [First card ↓](#card-13)

---

## Card 13

### The extra-agent trap

> **A second agent can multiply an unclear task.**
>
> More agents add handoffs, coordination, and integration. First establish a clear single-agent loop. Add complexity when a specific bottleneck gives you a reason to compare it.

**In the wild:** One agent can investigate a retry bug, change scoring, run checks, and present the diff.

**Takeaway:** Name the bottleneck before adding another agent; keep planning proportionate.

[Optional practice: session 13](../learning-plan.md#session-13-start-with-a-simple-workflow) · Go deeper: [Single-agent patterns](../agent-patterns/single-agent.md) · [Agentic development](../context-engineering/agentic-dev.md)

---

## Card 14

### The telephone game

> **Every agent handoff can lose part of the story.**
>
> Tightly coupled specialists may work better as skills and tools in one shared loop. Separate agents can still help with independent work, verification, or permission boundaries. Compare outcomes on your tasks.

**In the wild:** Cloudflare’s December security account reports two models agreeing about an exploit that never ran. Its revised process asks a checker for source evidence; unresolved prerequisites stay explicit.

**Takeaway:** Split work where the boundary helps. Measure the trade-off.

[Optional practice: session 14](../learning-plan.md#session-14-delegate-only-with-a-testable-reason) · Go deeper: [Source-backed checking](../verification/agent-evaluation.md#december-2026-record-validation-is-not-finding-validation) · [Multi-agent coordination](../agent-patterns/multi-agent.md#december-2026-agreement-can-hide-a-miss) · [Orchestration layer](../context-engineering/orchestration-layer.md)

---

## Card 15

### The identity gap

> **Your approval is not the same thing as a working credential.**
>
> An action needs both authority and an integration that can execute it. User identity, service accounts, and scheduled jobs can have different permissions. A tool list controls discovery; access needs an enforced policy.

**In the wild:** Uber’s Vibe account says calls carry the current user’s identity and delete/transfer tools only request confirmation. LangChain separately scopes personal email tools by audience. Both are reports, not independently tested boundaries.

**Takeaway:** Check current identity, audience and enforced policy when the action runs.

[Optional practice: session 15](../learning-plan.md#session-15-autonomy-recovery-and-review) · Go deeper: [Autonomy](../agent-patterns/autonomy.md) · [Production lessons](../agent-patterns/production.md#december-2026-identity-also-needs-an-audience) · [Vibe controls](../agent-patterns/production.md#december-2026-recovery-and-release-authority-differ) · [Tool-policy distinction](../context-engineering/tool-layer.md#november-2026-discovery-is-not-authorisation)

---

## Card 16

### The moving bottleneck

> **When code gets cheaper, the queue moves somewhere else.**
>
> Faster generation can shift waiting time into review, CI, and integration. Count useful delivery and rework, rather than treating more code or more PRs as the result.

**In the wild:** Microsoft Digital’s December account separates policy eligibility from operational readiness. Its 24-hour review window does not guarantee feature activation. This is a reported corporate-tenant process, not a general deadline.

**Takeaway:** Find the slowest part of the whole system.

[Optional practice: session 16](../learning-plan.md#session-16-evidence-and-team-recommendation) · Go deeper: [Agent evaluation](../verification/agent-evaluation.md) · [Verification sources](../verification/sources.md) · [CircleCI’s reported case](../companies/circleci/research.md) · [Microsoft’s release boundary](../agent-patterns/production.md#december-2026-a-review-window-is-not-activation)

---

## Lab card

### Compare and decide

> {: .try-it }
> **Put the four cards to work.**
>
> Compare your simple workflow with a justified alternative on matched tasks and budgets. If delegation has no clear purpose, compare another workflow change. Include a held-out task.

**Your evidence:** A repeatable workflow, results table, and recommendation. Explain one architectural choice without AI before finalising it.

**Keep in mind:** Record integration/review effort, failures, and cost as well as elapsed time. Keep your claims within the evidence.

[Open the full lab brief](../learning-plan.md#lab-4-compare-and-decide)

[← All decks](index.md) · [Previous deck](week-3.md) · [Optional framework survey](../learning-plan.md#optional-framework-survey-and-deep-reads)
