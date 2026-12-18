---
title: Microsoft — bite-sized ideas
parent: Microsoft Company Slides
nav_order: 1
nav_exclude: true
last_updated: '2026-12-18'
cache_schema: 1
derived_from: companies/microsoft/research.md
research_checked: '2026-12-18'
evidence_since: '2025-10-01'
---

# Microsoft — bite-sized ideas

Recent AI-assisted development evidence, scoped to the inspected cases. Publication/revision dates differ from practice dates.

## Card 01

### Adoption is not an outcome

> **A tried tool is not a completed change.**
>
> Reported company use · July 2026 study of January–April. Adoption and sustained use were distinct measures.

**In the wild:** The study concerns CLI agents in an organisation already using other AI tooling.

**Takeaway:** State the denominator and observation window.

[Optional practice: inspect the boundary](workflow.md#optional-practice) · [Detailed research](research.md) · [Source record](sources.md#s01)

---

## Card 02

### Output is a proxy

> **More merged PRs leave an unanswered question.**
>
> Reported company use · July 2026. The study leaves software quality unresolved.

**In the wild:** PR throughput cannot establish customer value on its own.

**Takeaway:** Measure what can get worse as well as what gets faster.

[Optional practice: inspect the boundary](workflow.md#optional-practice) · [Detailed research](research.md) · [Source record](sources.md#s01)

---

## Card 03

### Inspectable instructions

> **Published guidance is an artifact you can question.**
>
> Published artifact · pinned October 12, 2026. VS Code specifies scoped validation.

**In the wild:** Reading the file does not prove that an agent obeyed it.

**Takeaway:** Distinguish intended checks from executed checks.

[Optional practice: inspect the boundary](workflow.md#optional-practice) · [Detailed research](research.md) · [Source record](sources.md#s02)

---

## Card 04

### Research code has an owner

> **Assisted analysis still needs accountable authors.**
>
> Reported team use · July 2026. The authors disclose assisted analysis-code creation and verification.

**In the wild:** The disclosure is not an independent re-execution.

**Takeaway:** Keep methodological decisions and code validation reviewable.

[Optional practice: inspect the boundary](workflow.md#optional-practice) · [Detailed research](research.md) · [Source record](sources.md#s01)

---

## Card 05

### The clock is not the release

> **A review deadline does not activate a feature.**
>
> Reported team use · published 17 December 2026. Microsoft Digital separates the policy-review window from eligibility, policy stops and operational readiness.

**In the wild:** An early audit found a recommendation based on an unclear product description. The team added clarification checks; their effectiveness was not independently tested here.

**Takeaway:** Record the recommendation, policy decision and actual activation separately. This is corporate-tenant enablement, not a code-merge rule.

[Optional practice: inspect the boundary](workflow.md#optional-practice) · [Case and limits](research.md#december-tenant-enablement-has-its-own-boundaries) · [Source](sources.md#s04)
