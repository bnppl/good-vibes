---
title: CircleCI
parent: Companies
nav_order: 19
company_profile: true
company_id: circleci
industry: CI/CD / developer tooling
organisation_context: Private company
research_checked: '2026-11-30'
evidence_since: '2025-10-01'
published: '2026-11-19'
evidence_kind: Reported team use
last_updated: '2026-11-30'
last_read: null
status: unread
canonical_name: CircleCI
has_children: true
cache_schema: 1
aliases:
- Circle CI
practice_focus: coding-workflows
focus_note: Chunk factory team and its repositories; wider review activity is a separate population.
research_cutoff: '2026-11-30'
tagline: Plan approval, durable coordination and a human merge boundary
summary: A November team retrospective fills the earlier internal-workflow gap. Its reported delivery improvements
  are scoped observations, not controlled productivity evidence.
strengths:
- Reviewable plans
- Durable coordination
- Layered validation
tools_summary: Reported Chunk factory, CLI, worktrees, microVM sidecars and role-specific Claude agents; public
  factory access is waitlisted, not installed here.
slides_url: /companies/circleci/learn/
dimensions:
- id: D01
  title: Goal and bottleneck
  claim: C01
  detail: research.md#c01
  checked: '2026-11-30'
  position: Reduce review and coordination queues around agent-written changes in the Chunk factory team.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D02
  title: Requirements and specification
  claim: C02
  detail: research.md#c02
  checked: '2026-11-30'
  position: An engineer approves the proposed design and work units before implementation.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D03
  title: Increment and planning
  claim: C03
  detail: research.md#c03
  checked: '2026-11-30'
  position: A plan contains individually implemented, tested and committed units.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D04
  title: Testing and verification
  claim: C04
  detail: research.md#c04
  checked: '2026-11-30'
  position: Sidecar checks and prompt reviews precede ordinary repository CI; a passing-test release failure motivated
    broader risk review.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
    Tests did not prevent every release failure.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D05
  title: Design and refactoring
  claim: C05
  detail: research.md#c05
  checked: '2026-11-30'
  position: A general refactoring method is not established by the factory account.
  evidence: Not established
  source: ''
  qualification: The source discusses design review, not a general architecture/refactoring practice.
  evidence_kind: Not established
  published: Not established
  practice_date: Not established
  source_id: ''
  ai_specific: false
  source_format: Not established
- id: D06
  title: Human understanding and review
  claim: C06
  detail: research.md#c06
  checked: '2026-11-30'
  position: Engineers review plans and make the final merge decision.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
    Approval, merge and production deployment remain distinct.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D07
  title: Agent autonomy and coordination
  claim: C07
  detail: research.md#c07
  checked: '2026-11-30'
  position: A conductor assigns narrow planner, scout, builder and QA responsibilities; mechanical Git tasks use
    ordinary workers.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D08
  title: Context and durable state
  claim: C08
  detail: research.md#c08
  checked: '2026-11-30'
  position: Durable plan history survives worker interruptions outside agent conversations.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
    Durable orchestration is not proof of application-data persistence.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D09
  title: Tooling and environment
  claim: C09
  detail: research.md#c09
  checked: '2026-11-30'
  position: The team reports Chunk CLI, per-plan worktrees, Linux microVM sidecars and role-specific Claude agents.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
    Exact model snapshots and reproducible public factory access were not verified.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D10
  title: Integration and release
  claim: C10
  detail: research.md#c10
  checked: '2026-11-30'
  position: CI and bot approval make a PR ready; an engineer merges, then the plan closes.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
    Production deployment authority is not established.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D11
  title: Boundaries and safeguards
  claim: C11
  detail: research.md#c11
  checked: '2026-11-30'
  position: The account reports stage-specific task restrictions and short-lived user-associated credentials.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
    No independent containment audit was performed.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
- id: D12
  title: Evaluation and tradeoffs
  claim: C12
  detail: research.md#c12
  checked: '2026-11-30'
  position: Reported merge volume and waiting-time improvements concern factory repositories; they are not causal
    productivity estimates.
  evidence: Stated
  source: https://circleci.com/blog/chunk-factory/
  qualification: Chunk factory team retrospective, not all CircleCI engineering or independently observed execution.
    Three repositories underpin the merge-volume figure; review activity has a broader population. No controlled
    counterfactual.
  evidence_kind: Reported team use
  published: '2026-11-19'
  practice_date: Before 19 November 2026; charts span June–November, exact sessions unknown
  source_id: S06
  ai_specific: true
  source_format: Authored engineering retrospective
comparison_group: developer-tools
---

# CircleCI — Chunk factory field notes

[Research](research.md) · [Workflow](workflow.md) · [Sources](sources.md) · [Slides](slides.md) · [Slideshow]({{ '/companies/circleci/learn/' | relative_url }})

## A dated case replaces the earlier gap

Michael Webster's 19 November account describes his team's factory, including plan review, isolated units, failure feedback and a human merge decision. This is reported team use, not a controlled comparison or evidence that every CircleCI team follows the same workflow. [S06](sources.md#s06)

The [October snapshot](background.md) remains available. Customer telemetry and product announcements still do not establish internal use; this new first-person retrospective supplies the missing kind of evidence.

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

<a id="an-explicit-gap-with-useful-surrounding-evidence"></a>

Earlier evidence-boundary sections are historical; see the [October background and update note](background.md).
