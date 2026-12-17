---
title: Uber — source findings
parent: Uber
nav_order: 2
last_updated: '2026-12-17'
research_checked: '2026-12-17'
research_cutoff: '2026-12-17'
evidence_since: '2025-10-01'
last_read: null
status: unread
cache_schema: 1
---

# Uber: source findings

[Profile](index.md) · [Research](research.md)

S01–S03 were inspected **26 October 2026**; later records retain their own inspection dates, including S06 on **17 December**. No tools, services or experiments were executed. Dates below are publication/revision dates, not inspection dates substituted for freshness. Original pages may change; pinned artifacts preserve only the stated revision.

<a id="s01"></a>

## S01 · Running a Software Factory Efficiently at Uber Scale

- **Author:** Uday Kiran Medisetty
- **Published / revision:** 2026-08-27
- **Practice period:** February–August 2026 measurements; exact task dates not established
- **Checked:** 2026-10-26
- **Kind / format:** Reported company use / Authored engineering article
- **Original:** [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/gb/en/blog/efficient-software-factory/)
- **Inspected scope:** Public authored body or pinned file; source claims inspected, no independent execution.
- **Finding:** Reports managed coding, review, CI-repair and maintenance agents; real-task model benchmarks; gateway access; session/token optimizations and outcome-denominated cost/quality measures.
- **Supports:** C01, C03, C04, C07, C08, C09, C10, C11, C12
- **Limits:** Self-reported internal results. Tool adoption and attributed PRs are not customer value. No full private harness, release policy or independent reproduction inspected.

<a id="s02"></a>

## S02 · Lessons from Building a First-Pass AI PRD Reviewer at Uber

- **Author:** Lakshmi Ashok
- **Published / revision:** 2026-05-12
- **Practice period:** Trial before publication; exact sessions not established
- **Checked:** 2026-10-26
- **Kind / format:** Reported team use / Authored engineering article
- **Original:** [Lessons from Building a First-Pass AI PRD Reviewer at Uber](https://www.uber.com/us/en/blog/first-pass-prd/)
- **Inspected scope:** Public authored body or pinned file; source claims inspected, no independent execution.
- **Finding:** PRD Evaluator retrieves organisational context and identifies prioritized readiness gaps upstream of ordinary expert approval.
- **Supports:** C02, C06
- **Limits:** A product-development review aid, not an autonomous requirements approver or evidence of every Uber team’s practice.

<a id="s03"></a>

## S03 · Cadence public repository

- **Author:** Cadence project maintainers
- **Published / revision:** Undated living repository; not current-window support
- **Practice period:** Background only
- **Checked:** 2026-10-26
- **Kind / format:** Published artifact / Repository landing page
- **Original:** [Cadence public repository](https://github.com/cadence-workflow/cadence)
- **Inspected scope:** Public authored body or pinned file; source claims inspected, no independent execution.
- **Finding:** Public durable-workflow project originated at Uber and is now a community project.
- **Supports:** Background / contextual qualification only
- **Limits:** OSS selection background, not evidence that Uber’s internal coding agents are public or that this repository was built with them.

## Evidence not established

No private configuration, exact current installed stack, undisclosed permissions, protected-test policy or missing release authority is manufactured from public examples. Vendor and practitioner reports retain their attribution. Exact practice dates remain unknown where sources do not supply them.

<a id="s04"></a>

## S04 · How Uber Evals 1 Million Agent Skill Invocations a Month

- **Authors:** Andrew Mager, Jason Varbedain, Uday Kiran Medisetty
- **Published:** 2026-11-23
- **Practice period:** Marketplace and evaluation work before publication; exact ablation trial dates not established; usage figures describe March–October 2026, not a productivity trial.
- **Checked:** 2026-11-24
- **Kind / format:** Reported company use / Authored engineering article
- **Original:** [Uber Engineering](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)
- **Inspected scope:** Full public article body fetched directly; search excerpts cross-checked. No private artifacts, runtime, transcripts or independent experiments inspected.
- **Findings:** Skill ownership and review tiers, spec-based authoring, isolated with/without-skill comparisons, separate outcome/trajectory measures, failure reports and maintenance-PR feedback. Concurrent temporary-file interference is a reported failure.
- **Supports:** C12; November research, workflow and card 05. Adds context to existing tool discussion without changing older claim dates.
- **Limits:** Self-report; fixed public model/harness versions and exact ablation trial sample are not established. Proposed A/B testing and per-model compilation remain future work. No reproducible public installation of internal aifx or Skill Workshop established.

<a id="s05"></a>

## S05 · Vibe internal-app platform

- **Author / original:** Jason Varbedian, [Uber Engineering](https://www.uber.com/us/en/blog/ai-vibe-coding/). Published **10 December 2026**; inspected **11 December**. Practice predates publication; exact migration dates are not stated.
- **Kind / scope:** Reported team use / authored engineering account. Full public body inspected; no private configuration or execution. Supports **C05** and the separate Vibe workflow/card/route.
- **Findings:** Spec-guided staging/browser verification, storage migration, user-identity passthrough, confirmation-only destructive requests and version recovery; graduated apps release from main. Platform maintenance also uses staging regression checks.
- **Limits:** Internal employee apps, not customer-facing products or all Uber teams. Survey savings and activity counts are self-reported, not causal comparisons. No public Vibe installation or independently verified security guarantee. External access and expanded persistent workflows are future work.

<a id="s06"></a>

## S06 · Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests

- **Author / original:** Uday Kiran Medisetty and coauthors, [Uber Engineering](https://www.uber.com/us/en/blog/uber-swe-benchmark/). **Published:** 16 December 2026. **Practice:** dashboards as of 15 December; exact trial dates unknown. **Inspected:** 17 December, full original body retrieved directly after web-page retrieval failed. Read selection, task validation, leakage, gates, judges, runtime, results and future work. No private artifact or experiment was executed.
- **Kind:** Stated · Reported company use. Supports C12 and the separate evaluation workflow/Card 07; earlier dimensions retain their own sources/dates.
- **Population:** 1,075 merged-PR tasks across Go, Java and Python monorepos; 19 models measured across all three. Go effort sweeps are separate. The displayed GPT-6.3 Astra Java/Python scores are projected from Go, not observed results. Selection requires merged changes and human review; this is not a representative sample of every engineering task.
- **Task oracle:** Held-out tests must fail on the base and pass with the gold patch. An early run found a reachable solution in Git history; the account reports blocking revealing commands. This is a mitigation report, not proof of complete non-leakage. Private tasks do not prove absence from vendor training.
- **Scoring:** Build/lint, hidden fail-to-pass tests, existing-test integrity and scope gates precede quality review; the coverage gate is Go-specific. Task validity is checked once, not a candidate outcome. Composite score multiplies gate pass rate by mean quality among passing patches; equal composites can hide different failure/quality mixes. Three judge votes are not three independent model families.
- **Limits:** Claude-judge preference risk, run flakiness, fixed per-repository effort settings and mixed observed/projected chart points. Vendor list-price/token estimates are lower bounds, not measured whole-delivery cost. Shared bootstrap ranks do not prove equivalence. Per-task rubrics, a judge panel and additional managed-agent tasks are future work. Private corpora/runtime and exact installed CLI revisions were not independently inspected; no general model winner or causal productivity result is adopted.
