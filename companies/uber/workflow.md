---
title: Uber — workflow and optional practice
parent: Uber
nav_order: 3
last_updated: '2026-12-17'
research_checked: '2026-12-17'
research_cutoff: '2026-12-17'
evidence_since: '2025-10-01'
last_read: null
status: unread
cache_schema: 1
---

# Uber: workflow and optional practice

[Research](research.md) · [Sources](sources.md)

## Observed workflow map

This map links documented stages; it is not a claim that every team follows one universal sequence.

| Stage | Evidence to inspect | Observation boundary |
|---|---|---|
| Requirements and specification | [C02](research.md#c02) | The evaluator strengthens an input artifact; it does not make the final approval decision. |
| Increment and planning | [C03](research.md#c03) | An August routing strategy, not a fixed staffing model or universal task size. |
| Testing and verification | [C04](research.md#c04) | Precision, recall, noise and latency are task measures, not proof of bug-free code. |
| Human understanding and review | [C06](research.md#c06) | This concerns PRD review; exact code-review depth differs by managed workflow. |
| Agent autonomy and coordination | [C07](research.md#c07) | No blanket unattended production-release authority is established. |
| Context and durable state | [C08](research.md#c08) | An internal platform account; private retrieval rules and every memory layout were not inspected. |
| Integration and release | [C10](research.md#c10) | A complete approval, deployment and rollback policy remains unestablished. |
| Boundaries and safeguards | [C11](research.md#c11) | Gateway presence does not establish every task’s effective permission set. |
| Evaluation and tradeoffs | [C12](research.md#c12) | Usage growth or a cheaper session alone does not demonstrate more customer value. |

<a id="optional-practice"></a>

## Optional practice — our adaptation

Use an isolated toy event processor to practise evidence-based delegation. This exercise is proposed here; it is not a reported company implementation, benchmark, prescribed workflow or proof of effectiveness.

Agree the observable contract before prompting an agent: an isolated account starts at zero; event A adds ten points exactly once; duplicate delivery has no extra effect; durable state survives a runtime restart; a different event B adds a further ten. Keep a human-reviewed copy of these expected observations outside the agent-editable implementation.

| Step | Action | Independent observation |
|---|---|---|
| 0 | Create an isolated account | Balance is 0. |
| 1 | Deliver event A | Balance is 10. |
| 2 | Deliver event A again | Balance remains 10. |
| 3 | Restart only the runtime, retaining durable storage | Read balance before any replay: still 10. |
| 4 | Replay A after restart | Balance remains 10. |
| 5 | Deliver distinct event B | Balance becomes 20. |

A balance of ten only after replay cannot demonstrate persistence through restart. Record both state observations. Also try malformed input and a controlled failure around the write boundary; explicitly define what atomicity guarantee you intend to test rather than assuming a passing happy path proves it.

Ask an agent for a bounded implementation or inspection, then capture the patch, commands, actual output and remaining uncertainty. Use an independent process to read stored state. If the implementation changes a test or expectation, review the semantic change separately. A screenshot, prose explanation or claimed successful command is not the state observation itself.

Compare the initial and final change using completion, reviewer effort, defect discoveries and cost per accepted task. Do not reward token consumption or generated line count. Decide approval, merge and deployment authority before the run, and use only an environment whose access matches the task.

## Skill maintenance extension — our adaptation

The [November account](sources.md#s04) adds an evaluation loop to the observed map; it is not a mandatory step for every Uber change. Retain the existing reward contract above. As an optional separate exercise, replay a natural request with and without one skill from identical isolated states, blind the review where practical, and compare outcome quality and cost. Record host/model/skill revisions. Include a concurrent-session check if the skill writes temporary files. Keep a failure report separate from an approved skill change; do not install a guessed internal platform.

## Separate Vibe flow — December report

[Reported internal-app case](sources.md#s05): app spec/context → agent build → staging/browser verification → publish. Keep this distinct from the PRD evaluator and August software factory. Version recovery is available; graduated apps publish only from main-branch releases. Delete/transfer confirmation is a separate action boundary, not a universal publish approval.

**Our optional extension:** on an owned disposable app, preserve a reference behaviour, migrate storage, test staging and restoration, and compare observations. Separately test a synthetic destructive request with confirmation withheld/expired and authorised work still functioning. No Uber platform is installed or reproduced by this exercise.

## December: observed benchmark workflow

This is separate from the Vibe release route and November skill workshop. [S06](sources.md#s06)

| Phase | Reported check |
|---|---|
| Select and reconstruct | Start from reviewed merged PRs; rewrite solution descriptions as tasks and pin the base environment. |
| Validate the task | Hidden tests fail before the fix; the gold patch builds, tests and lints clean. Reject ineffective oracles. |
| Isolate and protect | Fresh run environment; hide tests/solution and mitigate access through history. This is not proof against every leak. |
| Score candidates | Separate machine gates, passing-patch review quality and task cost. Keep repository/effort settings explicit. |
| Interpret results | Report uncertainty, flakiness and projected points separately; future rubric/judge changes remain future work. |

**Our adaptation:** construct a few owned disposable fixtures, prove the oracle detects the intended defect and test an answer-free agent snapshot. Protect checks from candidate writes and retain actual run evidence. No private Uber system is installed by this exercise.
