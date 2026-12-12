---
title: "02 · Give the agent what it needs"
parent: Learning Deck
nav_order: 2
last_updated: 2026-12-12
---

# 02 · Give the agent what it needs

**What's causing the mistakes?** Diagnose a failure, then change one part of the workflow.

Four quick ideas · around 30 seconds each · optional deeper reading.

[All decks](index.md) · [First card ↓](#card-05)

---

## Card 05

### The context buffet

> **More context can make an agent less useful.**
>
> Dumping a whole repository into context gives useful facts more noise to compete with. Search for the missing fact, read the relevant slice, and keep the full evidence accessible by path. Compression can also discard facts you still need.

**In the wild:** The agent finds the current XP service and reports the obsolete helper in the docs. Its proposed correction waits for source and scope checks.

**Takeaway:** Retrieve precisely and check what survives compaction. Less context is not automatically better.

[Optional practice: session 5](../learning-plan.md#session-5-retrieval-that-fits-the-task) · Go deeper: [Knowledge layer](../context-engineering/knowledge-layer.md) · [Tool layer](../context-engineering/tool-layer.md) · [Compaction evidence](../context-engineering/orchestration-layer.md#november-2026-compaction-policy-depends-on-the-model-and-task)

---

## Card 06

### The missing feedback

> **A test the agent never sees cannot help it fix anything.**
>
> A harness connects the model to tools, checks, state, and permissions. Feedback only helps the next decision when it reaches the agent in a form it can act on.

**In the wild:** A December preprint finds that changing the harness around the same model changes measured safety behaviour. Orderings vary by task and model; this is experimental evidence, not a safest-harness ranking.

**Takeaway:** Use the trace to choose one change, then test whether it helps.

[Optional practice: session 6](../learning-plan.md#session-6-harness-engineering) · Go deeper: [Diagnose the limit](../context-engineering/harness-engineering.md#december-2026-diagnose-the-limit-before-changing-the-harness) · [Safety-transfer check](../verification/agent-evaluation.md#december-2026-safety-results-do-not-transfer-automatically) · [Model–harness fit](../context-engineering/harness-engineering.md#december-2026-test-the-presets-keep-the-boundary)

---

## Card 07

### The dead-end error

> **“Something went wrong” is an expensive tool response.**
>
> Vague errors encourage retries without a new hypothesis. Useful errors identify the failed operation, what changed, and what the agent can check next. Keep sensitive details out of the message.

**In the wild:** “Unknown learner ID; no record changed” is more useful than “Failed.”

**Takeaway:** Design error messages for the next decision.

[Optional practice: session 7](../learning-plan.md#session-7-tool-interfaces-and-useful-traces) · Go deeper: [Tool engineering](../context-engineering/tool-engineering.md) · [Agent evaluation](../verification/agent-evaluation.md)

---

## Card 08

### The handoff problem

> **A fresh chat forgets more than your code.**
>
> The files survive. The reasons, unchecked assumptions, and failed approaches may not. A dated handoff should record the goal, revision, verified state, open questions, and next action. Include remote task IDs, pending operations and explicit completion state.

**In the wild:** Pocock’s 5 December published handoff skill asks the next agent to recheck branches, PRs and issues. These instructions were inspected, not executed.

**Takeaway:** Recheck changing state before acting; label untested guesses.

[Optional practice: session 8](../learning-plan.md#session-8-state-across-context-windows) · Go deeper: [Dated handoffs](../verification/characterization-and-handoff.md#december-2026-a-handoff-is-a-dated-snapshot) · [Memory layer](../context-engineering/memory-layer.md) · [Orchestration layer](../context-engineering/orchestration-layer.md) · [Remote task state](../context-engineering/tool-layer.md#november-2026-a-remote-task-handle-is-not-a-result) · [Stream completion](../agent-patterns/production.md#november-2026-partial-output-is-not-completion)

---

## Lab card

### Change one variable

> {: .try-it }
> **Put the four cards to work.**
>
> Choose one instruction, retrieval, tool, or feedback change. Restore matched starting states, repeat selected tasks under both configurations, then try held-out tasks.

**Your evidence:** A comparison table and a keep/reject decision covering correctness, review/rework, elapsed time, and cost.

**Keep in mind:** Keep versions fixed where possible, document changes, and keep the rubric stable. Report small-sample limits.

[Open the full lab brief](../learning-plan.md#lab-2-change-one-variable)

[← All decks](index.md) · [Previous deck](week-1.md) · [Next deck →](week-3.md)
