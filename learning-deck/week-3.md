---
title: "03 · Make good work survive"
parent: Learning Deck
nav_order: 3
last_updated: '2026-12-15'
---

# 03 · Make good work survive

**Will this hold up next session?** Carry behaviour, intent, and access boundaries across sessions.

Four quick ideas · around 30 seconds each · optional deeper reading.

[All decks](index.md) · [First card ↓](#card-09)

---

## Card 09

### The disappearing fix

> **Today’s feature can quietly undo yesterday’s fix.**
>
> Agents working in fresh sessions may not know which old behaviours matter. Executable examples preserve those agreements across changes, even when the conversation has disappeared.

**In the wild:** Coinbase’s December Pain2PR account retains lessons from merged and closed PRs for later work. Those retrieved lessons complement executable regression checks; they do not replace them.

**Takeaway:** Protect existing behaviour alongside the new feature.

[Optional practice: session 9](../learning-plan.md#session-9-behaviour-across-sessions) · Go deeper: [Cross-session regression](../verification/cross-session-regression.md) · [BDD for agents](../verification/bdd-for-agents.md) · [Dated memory case](../context-engineering/memory-layer.md#december-2026-learn-from-closed-work-too)

---

## Card 10

### The border problem

> **Two correct components can still make one broken feature.**
>
> A unit test can prove local behaviour while missing a disagreement at an interface. Contracts and integration checks help you examine the crossing point. Each check still has blind spots.

**In the wild:** Scoring calculates the right XP. Sync sends it in a format the server rejects.

**Takeaway:** Check the agreement between components.

[Optional practice: session 10](../learning-plan.md#session-10-boundaries-and-the-right-checks) · Go deeper: [DDD boundaries](../verification/ddd-boundaries.md) · [Contract testing](../verification/contract-testing.md)

---

## Card 11

### The unlocked door

> **“Please don’t” is a prompt. A denied write is a boundary.**
>
> Instructions influence behaviour. Permissions limit what actions can happen. Retrieved text cannot grant authority, even when it survives in a summary or a later session.

**In the wild:** GitLab’s sandbox tutorial checks activation with a blocked write. A completed flow can otherwise hide an unsandboxed run. Setup and runtime also have different boundaries. This is reported probe evidence, not a security guarantee.

**Takeaway:** Verify the prohibited effect never happened and legitimate work still succeeds. A denial log alone is insufficient. Process rules need separate evidence too: a passing patch does not show that a required step was triggered and followed.

[Optional practice: session 11](../learning-plan.md#session-11-permissions-and-prompt-injection) · Go deeper: [Agent security and containment](../verification/agent-security.md) · [Process checks](../verification/agent-evaluation.md#december-2026-a-correct-patch-does-not-prove-the-process)

---

## Card 12

### The agreeable safety net

> **Your AI can write a bug and a test that agrees with it.**
>
> Implementation and tests can share the same misunderstanding. A deliberate regression checks whether your safety net rejects a known defect. It does not prove the suite catches every defect.

**In the wild:** Tessl’s inspected SDD scripts check metadata and file paths, not behaviour. A missing specs directory also exits successfully. A linked test can exist without checking the requirement; these scripts were read, not executed.

**Takeaway:** Record where expected results came from, then check they can reject a known defect.

[Optional practice: session 12](../learning-plan.md#session-12-test-the-safety-net-and-the-handoff) · Go deeper: [Test the tests](../verification/test-the-tests.md) · [Characterization and handoff](../verification/characterization-and-handoff.md) · [Tessl check scope](../frameworks/tessl.md#how-it-works) · [Security-review context](../verification/agent-evaluation.md#december-2026-a-specification-is-not-a-security-verdict)

---

## Lab card

### Resume safely

> {: .try-it }
> **Put the four cards to work.**
>
> Finish a small feature and hand it to a fresh session. Extend it, rerun earlier scenarios, and confirm a deliberate regression is caught in an isolated copy.

**Your evidence:** A checked handoff, a caught regression, and denial evidence for a benign prohibited operation against resources you control.

**Keep in mind:** Use disposable fixtures and synthetic data. Record which access path was tested and what remains untested; never use production systems or real secrets.

[Open the full lab brief](../learning-plan.md#lab-3-resume-safely)

[← All decks](index.md) · [Previous deck](week-2.md) · [Next deck →](week-4.md)
