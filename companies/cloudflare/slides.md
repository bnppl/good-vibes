---
title: Cloudflare — bite-sized ideas
parent: Cloudflare Company Slides
nav_order: 1
nav_exclude: true
last_updated: 2026-12-10
cache_schema: 1
derived_from: companies/cloudflare/research.md
research_checked: '2026-12-10'
evidence_since: '2025-10-01'
---

# Cloudflare — small ideas from reported practice

Window: 1 October 2025–10 December 2026. Each card names its evidence kind and date. [Detailed research](research.md) retains the scope and limits.

## Card 01

### Standards with authority

> **Approved and enforced are different states.**
>
> Reported company use · published 2026-08-04. Codex governance separates publication from blocking requirements.

**In the wild:** Codex usage and review activity during 2026 before publication. Standards findings and withheld approvals are not confirmed defect counts.

**Takeaway:** Make the authority behind an automated finding visible.

[Optional practice: try the observation boundary](workflow.md#optional-practice) · [Detailed evidence](research.md) · [Source register](sources.md#s02)

---

## Card 02

### A bounded review system

> **Seven opinions do not automatically make one reliable review.**
>
> Reported team use · published 2026-04-20. The coordinator combines findings and manages operational failures.

**In the wild:** Reported review runs from 2026-03-10 through 2026-04-09. Live article inspected; exact model assignments may have evolved. No independent accuracy audit.

**Takeaway:** Study the aggregation and failure paths.

[Optional practice: try the observation boundary](workflow.md#optional-practice) · [Detailed evidence](research.md) · [Source register](sources.md#s03)

---

## Card 03

### The source of context

> **Coding tools need more than a model endpoint.**
>
> Reported company use · published 2026-04-20. The internal account separates access, organisational context and enforcement.

**In the wild:** Retrospective of eleven months, plus usage at publication. A platform snapshot and product-linked company account, not a comprehensive private configuration.

**Takeaway:** Give each platform component a specific job.

[Optional practice: try the observation boundary](workflow.md#optional-practice) · [Detailed evidence](research.md) · [Source register](sources.md#s01)

---

## Card 04

### Human context

> **A diff does not contain every architectural reason.**
>
> Reported team use · published 2026-04-20. The review account explicitly retains human judgment for blind spots.

**In the wild:** Reported review runs from 2026-03-10 through 2026-04-09. Live article inspected; exact model assignments may have evolved. No independent accuracy audit.

**Takeaway:** Use the reviewer’s limitations to guide deeper checking.

[Optional practice: try the observation boundary](workflow.md#optional-practice) · [Detailed evidence](research.md) · [Source register](sources.md#s03)

---

## Card 05

### Before code

> **A design can receive feedback before implementation.**
>
> Reported company use · published 2026-08-04. The spec reviewer applies relevant standards earlier in the lifecycle.

**In the wild:** Codex usage and review activity during 2026 before publication. Standards findings and withheld approvals are not confirmed defect counts.

**Takeaway:** Keep specification review distinct from code review.

[Optional practice: try the observation boundary](workflow.md#optional-practice) · [Detailed evidence](research.md) · [Source register](sources.md#s02)

---

## Card 06

### Check the source, not the agreement

> **Two agents can agree about evidence that never existed.**
>
> Reported team use · published 9 December 2026. The security-audit account separates scripted coordination from model review and source checking.

**In the wild:** Cloudflare reports diff audits on internal merge requests and before/after tests for proposed fixes, followed by human review. The public source-only modes are not runtime proof.

**Takeaway:** Preserve evidence and unresolved prerequisites; a second opinion is not a reproduced result.

[Optional practice: check an owned fixture](workflow.md#optional-practice) · [Case and limits](research.md#december-a-source-check-is-not-a-vote) · [Sources](sources.md#s04)

---
