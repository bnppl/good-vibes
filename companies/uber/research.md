---
title: Uber — detailed research
parent: Uber
nav_order: 1
last_updated: '2026-12-17'
research_checked: '2026-12-17'
research_cutoff: '2026-12-17'
evidence_since: '2025-10-01'
last_read: null
status: unread
cache_schema: 1
---

# Uber: detailed AI-assisted development research

[Profile](index.md) · [Source register](sources.md) · [Workflow](workflow.md) · [Slides](slides.md)

Baseline reviewed **26 October 2026**; skill evidence inspected **24 November**, Vibe **11 December**, and UberBench **17 December**. PRD evaluation and managed engineering-agent platform accounts; not every Uber team’s private delivery process. Recent publication does not date every underlying practice.

## A real sequence: strengthen intent, then measure execution

The May PRD evaluator and August software-factory account describe different stages of development. Their relationship here is an analytical map, not a claim that every Uber change passes through one integrated pipeline. The PRD tool retrieves context and returns prioritized gaps before people make the expensive decision. The factory account describes the economics and engineering checks around execution. [S02](sources.md#s02) · [S01](sources.md#s01)

The useful distinction is between making an agent call cheaper and making a completed change better. A team could lower token cost while raising retries, review load or reverts. This cache therefore compares verification quality and outcome cost, rather than turning agent-attributed PR share into a productivity score.

## Model selection is an engineering decision

The reported reviewer benchmark uses known-defect PRs. That supplies a concrete way to compare a cheaper model against a more capable model without treating the vendor’s general benchmark as the answer. The article’s context limits, caching and tool-routing defaults are dated operational choices, not timeless recommendations. [S01](sources.md#s01)

## What the evidence cannot settle

The sources do not establish a single mandatory increment size, design/refactoring cadence, private production approval matrix or complete effective permission inventory. Cadence’s public source establishes a useful engineering background, not the code or runtime of Uber’s internal managed agents. [S03](sources.md#s03)

## Comparison claims

<a id="c01"></a>

### C01 · D01 · Goal and bottleneck

**Stated · Reported company use.** Optimize engineering outcomes and unit costs together.

Reported internal metrics, not an independent productivity experiment.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c02"></a>

### C02 · D02 · Requirements and specification

**Stated · Reported team use.** AI critiques PRDs before existing expert approval.

The evaluator strengthens an input artifact; it does not make the final approval decision.

Published / revision: **2026-05-12**. Practice: Trial before publication; exact sessions not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s02) · [Original source](https://www.uber.com/us/en/blog/first-pass-prd/)

<a id="c03"></a>

### C03 · D03 · Increment and planning

**Stated · Reported company use.** Primary models decompose work; cheaper subagents handle bounded tasks.

An August routing strategy, not a fixed staffing model or universal task size.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c04"></a>

### C04 · D04 · Testing and verification

**Stated · Reported company use.** Reviewer models are benchmarked against real PRs with known bugs.

Precision, recall, noise and latency are task measures, not proof of bug-free code.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c05"></a>

### C05 · D05 · Design and refactoring

**Stated · Reported team use.** Vibe agents migrate internal app storage with staging and end-to-end verification.

Reported internal-app platform migration, not an independently reproduced result or company-wide refactoring policy.

Published / revision: **2026-12-10**. Practice: Vibe migrations before publication; exact execution dates not stated. Checked: 2026-12-11. Format: Authored engineering article.

[Source record](sources.md#s05) · [Original source](https://www.uber.com/us/en/blog/ai-vibe-coding/)

<a id="c06"></a>

### C06 · D06 · Human understanding and review

**Stated · Reported team use.** Humans retain high-cost product approval and domain judgment.

This concerns PRD review; exact code-review depth differs by managed workflow.

Published / revision: **2026-05-12**. Practice: Trial before publication; exact sessions not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s02) · [Original source](https://www.uber.com/us/en/blog/first-pass-prd/)

<a id="c07"></a>

### C07 · D07 · Agent autonomy and coordination

**Stated · Reported company use.** Managed agents handle coding, CI repair and maintenance with escalation.

No blanket unattended production-release authority is established.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c08"></a>

### C08 · D08 · Context and durable state

**Stated · Reported company use.** Gateway tools and graph-grounded context reduce repeated discovery.

An internal platform account; private retrieval rules and every memory layout were not inspected.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c09"></a>

### C09 · D09 · Tooling and environment

**Stated · Reported company use.** A shared wrapper standardizes interactive agent configuration and cost visibility.

Specific defaults are dated and may change after publication.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c10"></a>

### C10 · D10 · Integration and release

**Stated · Reported company use.** Managed work is measured through merged PRs and other completed outcomes.

A complete approval, deployment and rollback policy remains unestablished.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c11"></a>

### C11 · D11 · Boundaries and safeguards

**Stated · Reported company use.** Internal MCP traffic uses a gateway for authentication and policy.

Gateway presence does not establish every task’s effective permission set.

Published / revision: **2026-08-27**. Practice: February–August 2026 measurements; exact task dates not established. Checked: 2026-10-26. Format: Authored engineering article.

[Source record](sources.md#s01) · [Original source](https://www.uber.com/gb/en/blog/efficient-software-factory/)

<a id="c12"></a>

### C12 · D12 · Evaluation and tradeoffs

**Stated · Reported company use.** Replay merged-PR tasks in isolated environments; report gate pass rate, passing-patch quality and cost per task separately.

December internal benchmark on private tasks; Claude-judge bias, flakiness and repository-specific settings limit transfer. Some displayed scores are projections, not measurements; no universal model ranking or independent reproduction.

Published / revision: **2026-12-16**. Practice: Benchmark dashboards as of 15 December 2026; exact trial dates unknown. Checked: 2026-12-17. Format: Authored engineering article.

[Source record](sources.md#s06) · [Original source](https://www.uber.com/us/en/blog/uber-swe-benchmark/)


## November 2026: skills have a retirement path

Uber reports replaying real prompts with and without skills in isolated environments, using blind answer comparisons alongside trajectory checks. Skill Workshop keeps intent in a spec and generates instructions and test prompts; failed maintenance PRs feed evaluation cases. A shared temporary commit-message file let concurrent sessions interfere with each other's PRs: a concrete isolation regression to retain. [S04](sources.md#s04)

The article separates currently described evaluation from future A/B canaries and model-specific compilation. It does not publish a fixed reproducible model/harness/sample for a general productivity claim. The invocation headline measures activity, not accepted delivery. Our adaptation is to retest a skill after model changes and keep, shorten or retire it based on outcomes, without imposing Uber's suggested evaluation mix as a standard.

**Claim history:** C12 previously used the August outcome-cost account ([S01](sources.md#s01)); that remains background support. November evidence extends the same evaluation dimension rather than reassigning the claim ID. Private Skill Workshop/aifx installation and company-wide compliance were not verified.

## December 2026: Vibe is a separate internal-app case

Jason Varbedian's [10 December account](sources.md#s05) describes employee-built internal apps, distinct from the earlier PRD and software-factory cases. An updated spec, staging slot and browser checks precede publication. Storage migrations use staging and end-to-end verification; C05 now records that bounded case rather than the older evidence gap.

Identity travels through the MCP Gateway as the current user; services apply existing access. Delete/transfer tools record a request, with execution conditional on confirmation. Ordinary app version recovery and the graduated main-branch release path are separate controls. No mandatory human gate is invented for every publish. Reported usage and owner-survey savings are not a controlled productivity result; external-user access remains proposed.

## December 2026: Verify the Benchmark Before Ranking the Agent

The [16 December UberBench account](sources.md#s06) replays owned merged-PR work in isolated environments. Task construction first checks whether held-out tests fail without the fix and pass with the human patch. A fixture-only rename failed that test of the oracle. An early agent also reached the solution through Git history: a base checkout alone did not hide the answer.

The report keeps machine gates, passing-patch quality and task cost visible beside a composite. A different valid implementation can receive full judge credit; similarity to the gold diff is not the only accepted result. Nevertheless, judge preference, task selection and flakiness remain. The displayed projected Java/Python scores for a Go-only entrant must not become a three-repository measurement.

This is a reported internal evaluation system, not a public benchmark installation or company-wide productivity trial. Generic quality rubrics and the current Claude judge are distinct from planned per-task rubrics and a judge panel. [S06](sources.md#s06)

**Claim history:** C12 retains the evaluation dimension. Its November position—skill/no-skill comparisons with blind judging and separate outcome, trajectory and cost measures—remains in [S04](sources.md#s04), the November chapter and Card 05. The December evidence extends that history; it does not erase the earlier skill study or change its inspection date.
