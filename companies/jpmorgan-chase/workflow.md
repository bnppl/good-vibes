---
parent: JPMorgan Chase
last_updated: '2026-12-05'
research_checked: '2026-12-05'
research_cutoff: '2026-12-05'
evidence_since: '2025-10-01'
last_read: null
status: unread
cache_schema: 1
title: JPMorgan Chase — workflow and optional practice
nav_order: 2
---

# JPMorgan Chase — workflow and optional practice

[Profile](index.md) · [Research](research.md) · [Source findings](sources.md)

## Observed account and its boundary

[Source S07](sources.md#s07) supports this bounded capability flow. It is a reported system arrangement, not a reproduced single-task trace or complete delivery pipeline.

| Phase | Cached evidence |
|---|---|
| Component checks | [C04](research.md#c04) |
| Assistant handoff | [C07](research.md#c07) |
| Engineer checkpoint | [C06](research.md#c06) |

Integrated repair is described as future packaging; current assistant proposals retain human review. Merge, release and rollback remain unknown. Preserve that distinction when adapting the case.

## Optional practice

**Suggested adaptation, not company practice.** Use a small reward service as a common contract when comparing the approaches. Keep this behavior independent of any agent-generated implementation:

| Step | Observation | Expected balance |
|---|---|---|
| 0 | Read an isolated initial account | 0 |
| 1 | Deliver event A | 10 |
| 2 | Deliver A again | 10 |
| 3 | Restart the service while retaining durable data; read before replay | 10 |
| 4 | Deliver A after restart | 10 |
| 5 | Deliver distinct event B | 20 |

Have the implementation expose `balance()`, `deliver(event_id)` and `restart_preserving_data()`. Run these observations through an external black-box check, rather than reading a test-owned substitute for the balance. The replay-only check cannot reveal whether the service lost its state at restart: the pre-replay read is essential.

Before asking an agent to implement or test it, record who may edit the contract, which files it may change, the command used to execute checks, and when a human decision is needed. Preserve the actual command output and changed-file list. A passing generated test suite is not a substitute for the observations above.

Also score the evidence itself: does the proposed source show a task, original input, actual executed checks and named decision authority? If any is missing, label it unknown rather than filling it with a generic bank policy.
