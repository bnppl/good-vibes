---
title: CircleCI — detailed AI-development research
parent: CircleCI
nav_order: 1
last_updated: '2026-11-30'
research_checked: '2026-11-30'
research_cutoff: '2026-11-30'
evidence_since: '2025-10-01'
last_read: null
status: unread
---

# CircleCI — detailed AI-development research

[Profile](index.md) · [Workflow](workflow.md) · [Sources](sources.md) · [Slides](slides.md)

## November 2026: Chunk factory

**Stated · Reported team use.** The team moved design decisions earlier after finding that prompt-to-PR work left important assumptions for late review. A conductor keeps plan state outside sessions, while agents handle judgment and ordinary workers perform mechanical Git operations. [S06](sources.md#s06)

The account's Go dependency update passed tests but broke a release. Its reported response was broader intent/risk review, not a claim that green tests establish safety. A separate client/server mismatch stalled plans and required an upgrade; durable state alone did not make operations reliable.

## Outcomes and limits

The report gives nearly eightfold weekly merge growth across three factory repositories and lower median merge time for the CLI repository. Automated review activity covers a wider population. These before/after observations lack a controlled counterfactual, comparable task-mix analysis and an independent defect outcome. They must not become a company-wide productivity multiplier.

## Tool availability

The article describes CLI commands and offers a factory waitlist. Current installation, access eligibility and exact model versions were not tested. This cache does not instruct readers to install an invented public factory package or enable its credentials. See the [workflow adaptation](workflow.md#optional-practice).

## Historical scope

[Archived October evidence boundary](background.md). S01–S05 retain their original inspection dates; S06 is the new case. No private system or production task was executed.

## Comparison claims

<a id="c01"></a>

### C01 · D01 · Goal and bottleneck

**Stated · Reported team use.** Reduce review and coordination queues around agent-written changes in the Chunk factory team.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c02"></a>

### C02 · D02 · Requirements and specification

**Stated · Reported team use.** An engineer approves the proposed design and work units before implementation.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c03"></a>

### C03 · D03 · Increment and planning

**Stated · Reported team use.** A plan contains individually implemented, tested and committed units.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c04"></a>

### C04 · D04 · Testing and verification

**Stated · Reported team use.** Sidecar checks and prompt reviews precede ordinary repository CI; a passing-test release failure motivated broader risk review.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution. Tests did not prevent every release failure.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c05"></a>

### C05 · D05 · Design and refactoring

**Not established · Not established.** A general refactoring method is not established by the factory account.

The source discusses design review, not a general architecture/refactoring practice.

Publication / revision: **Not established**. Practice: Not established. Checked: 2026-11-30. Format: Not established.

<a id="c06"></a>

### C06 · D06 · Human understanding and review

**Stated · Reported team use.** Engineers review plans and make the final merge decision.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution. Approval, merge and production deployment remain distinct.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c07"></a>

### C07 · D07 · Agent autonomy and coordination

**Stated · Reported team use.** A conductor assigns narrow planner, scout, builder and QA responsibilities; mechanical Git tasks use ordinary workers.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c08"></a>

### C08 · D08 · Context and durable state

**Stated · Reported team use.** Durable plan history survives worker interruptions outside agent conversations.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution. Durable orchestration is not proof of application-data persistence.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c09"></a>

### C09 · D09 · Tooling and environment

**Stated · Reported team use.** The team reports Chunk CLI, per-plan worktrees, Linux microVM sidecars and role-specific Claude agents.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution. Exact model snapshots and reproducible public factory access were not verified.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c10"></a>

### C10 · D10 · Integration and release

**Stated · Reported team use.** CI and bot approval make a PR ready; an engineer merges, then the plan closes.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution. Production deployment authority is not established.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c11"></a>

### C11 · D11 · Boundaries and safeguards

**Stated · Reported team use.** The account reports stage-specific task restrictions and short-lived user-associated credentials.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution. No independent containment audit was performed.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="c12"></a>

### C12 · D12 · Evaluation and tradeoffs

**Stated · Reported team use.** Reported merge volume and waiting-time improvements concern factory repositories; they are not causal productivity estimates.

Chunk factory team retrospective, not all CircleCI engineering or independently observed execution. Three repositories underpin the merge-volume figure; review activity has a broader population. No controlled counterfactual.

Publication / revision: **2026-11-19**. Practice: Before 19 November 2026; charts span June–November, exact sessions unknown. Checked: 2026-11-30. Format: Authored engineering retrospective.

[Source S06](sources.md#s06)

<a id="the-central-result-is-a-bounded-evidence-gap"></a>
<a id="why-this-is-still-a-useful-knowledge-base"></a>
<a id="evidence-that-would-change-the-profile"></a>
<a id="background-and-exclusions"></a>

Earlier evidence-boundary sections are historical; see the [October background and update note](background.md).
