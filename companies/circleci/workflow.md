---
title: CircleCI — workflow and optional practice
parent: CircleCI
nav_order: 2
last_updated: '2026-11-30'
research_checked: '2026-11-30'
research_cutoff: '2026-11-30'
evidence_since: '2025-10-01'
last_read: null
status: unread
---

# CircleCI — workflow and optional practice

[Profile](index.md) · [Research](research.md) · [Sources](sources.md#s06)

## Reported Chunk factory sequence

Publication: 19 November 2026. Reported team practice before publication; checked 30 November. These steps reconstruct S06, not an independently run workflow.

1. **Approve design and units · Human.** An architect proposes outcome, design and work units; an engineer approves before implementation.
2. **Prepare worktree and sidecar · Harness.** A plan gets a branch/worktree and an isolated development environment.
3. **Implement one unit · Agent.** Builder, scout and QA roles have distinct responsibilities; blockers remain explicit.
4. **Validate and review · Mixed.** Configured gates and prompt reviews return feedback before opening a PR.
5. **Open the pull request · Harness.** The proposed change links back to the plan.
6. **Check integration · Mixed.** Normal CI and automated review run; failures and conflicts return as corrective tasks.
7. **Decide whether to merge · Human.** Passing CI and bot approval produce readiness, not the final human decision.
8. **Merge and close plan · Human / Harness.** An engineer merges; the factory observes the merge and closes the plan.

Failures and comments return to build/validation; the diagram does not serialize every concurrent agent or imply autonomous production deployment.

<a id="optional-practice"></a>

## Optional practice

**Suggested adaptation, not reported company practice.** No proposed step below is evidence that the company follows it.

Collect three public sources: a product announcement, an industry report and a first-person development account. You can use the source register for the first two; use S06 for the third and keep its reported-team scope explicit.

1. For every source record publisher, author, publication/revision date, practice period and inspection date.
2. Identify the subject population: customers, employees, tutorial users or a named team.
3. Mark each relevant sentence as capability, advice, declared policy, reported action or observed artifact.
4. Try to extract task → agent action → independent check → integration decision. Leave any missing link empty.
5. Ask another reviewer to challenge one strong-sounding claim using only the cited source. Note whether the source supports that scope.
6. Reject any candidate that needs an invented test, model, approval rule or release result to complete the sequence.

**Success observations:** an announcement does not become adoption, customer data does not become an employee workflow, and missing evidence remains visible. The output is an auditable research record, not code or a productivity score.

<a id="no-observed-internal-workflow-established"></a>

Earlier evidence-boundary sections are historical; see the [October background and update note](background.md).
