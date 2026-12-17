---
title: Agent Evaluation
parent: Verification
nav_order: 11
last_updated: '2026-12-17'
last_read: null
status: unread
---

# Agent Evaluation: Measure the Workflow You Actually Use

## Two different questions

Application tests ask whether the resulting software behaves correctly on the cases checked. Agent evaluation asks whether a model, instructions, tools, and environment reliably complete representative tasks within acceptable constraints. A correct patch can still require excessive review, violate scope, or cost too much. An agent can also claim success without producing a working result.

Anthropic's [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (January 9, 2026) distinguishes tasks, repeated trials, traces, and actual outcomes. It recommends starting with 20–50 tasks drawn from real failures. Code-based checks, calibrated model grading, and human review serve different purposes. These are practical recommendations from that source, not a universal required dataset size.

## A small evaluation loop

The following is a suggested learning exercise. Start with five tasks you understand: a bug, feature, refactor, regression, and discovery task. Include ambiguous input where asking a question or stopping is correct. Add held-out tasks before tuning; grow the set as you encounter failures.

For each task, specify the starting commit and fixtures, the request, allowed actions, acceptance criteria, and limits. Write the rubric before inspecting candidate output. Prefer checks of observable outcomes over a prescribed sequence of tool calls: different valid implementations should be allowed.

Record each attempt independently:

| Field | What to record |
|---|---|
| Configuration | Model identifier, tool/harness version, instructions, permissions, date |
| Task and trial | Task ID, starting commit, fixtures, repeat number |
| Target identity | Running revision/run ID, base URL, fixture/database namespace |
| Correctness | Acceptance checks, existing regression checks, human assessment |
| Operational behaviour | Scope violations, failed tool calls, retries, need for intervention |
| Effort | Elapsed time, human review minutes, rework minutes |
| Resource use | Cost or tokens; mark unavailable values as unknown |
| Understanding | Human explanation of the approach and important failure modes |
| Evidence | Diff, final state, check output, redacted tool trace |

Reset the environment between attempts. Keep a copy of the task/rubric outside the candidate's writable workspace where practical. Inspect changes to tests and grading configuration: weakening an assertion must not count as fixing a bug. Protect authoritative checks through repository permissions and CI where the risk warrants it.

## Keep comparisons fair

Change one variable at a time: instructions, retrieval, tool interface, feedback, or orchestration. Keep other configuration and starting state fixed. Repeat selected tasks under each configuration and alternate run order when practical. Account for cache effects and document model or service changes you cannot control.

When choosing across model tiers, run both candidate harnesses on each model under the same task and budget protocol. A harness result on one model need not transfer to another. This is a proposed local comparison, informed by the [model–harness fit evidence](../context-engineering/sources.md#freehand-2026).

Report counts and variation alongside averages. Five learning tasks cannot justify a population-wide productivity claim. Distinguish improvement on tasks used for tuning from results on unseen tasks. If the same held-out tasks repeatedly guide revisions, they have become tuning data; reserve new ones before making broader claims.

Evaluate reliable completion under a fixed budget. A workflow that eventually succeeds after many attempts may be unsuitable when each request needs dependable execution. Set your quality floor before choosing on latency or cost.

## Diagnose failures before adding complexity

Inspect the outcome and the tool trace, then classify the failure: ambiguous requirement, missing/stale context, tool misuse, implementation error, inadequate verification, permission violation, or failed handoff. Record the evidence and an alternative explanation. A trace documents observable actions and outputs; it does not establish the model's internal reasoning. Redact sensitive values before storing traces.

Use deterministic checks for precise assertions and human review for intent and important trade-offs. If using a model grader, calibrate it against human-labelled examples, test whether it favours its own style, and keep it separate from the candidate's instructions. Do not let a fluent explanation override a failed outcome check.

## Action step

Create your task list and run record. Predict the effect of one proposed change, repeat the comparison, and write a keep/reject decision with limitations. Turn each informative failure into a new regression task.

## Cross-references

- [Learning plan](../learning-plan.md) — baseline and comparison labs.
- [Harness engineering](../context-engineering/harness-engineering.md) — the components being evaluated.
- [Test the tests](test-the-tests.md) — checking whether your correctness checks catch defects.
- [Security and containment](agent-security.md) — access boundaries and benign negative tests.

## Evaluate Discovery and Environment Failures Separately

A skill can work when named explicitly yet never be selected during real work. Compare natural requests with explicit invocation, then inspect discovery, adherence, and the final application separately. See the [skills exercise](../context-engineering/instruction-layer.md#october-2026-evaluate-whether-skills-are-discovered).

An older gap also matters: Anthropic's [infrastructure-noise study](https://www.anthropic.com/research/infrastructure-noise) (February 5, 2026) showed that resource configuration changed Terminal-Bench 2.0 outcomes. Record CPU/RAM allocations and hard limits, timeouts, dependency availability, and infrastructure errors. Report environment failures separately and retain them in the run accounting; do not quietly remove failed runs or relabel implementation errors. This evidence predates the July update but was missing from this chapter.

## November 2026: Stratify Outcomes, Not Just Activity

OpenAI's [18 November research-acceleration report](https://openai.com/index/research-acceleration-jagged-frontier/) separates usage telemetry, researcher surveys and research outputs. Estimated success varies by task category; activity measures such as changed code and experiment counts do not themselves establish faster research progress. API-equivalent usage is valued at list prices, not actual internal cost. These are internal AI-R&D observations, not an independent trial of ordinary product-development teams. The public report combines changing models and harnesses rather than identifying one reproducible configuration for a general productivity claim.

**Suggested adaptation:** Break your task results down by bug fix, feature, refactor and investigation. Keep human intervention and review cost visible in each group. A better aggregate can hide a regression in a task type you depend on.

## November 2026: Rediscovery Must Be Repeatable

Datadog's [18 November hunt account](https://www.datadoghq.com/blog/datadogs-agentic-vulnerability-hunting-system/) distinguishes finding a reference vulnerability at least once from finding it consistently across independent runs. The initial August benchmark contains 43 validated vulnerabilities across nine threat packs; a working stability threshold is seven detections in ten runs, not a universal standard. Packs, repository snapshots and configurations are frozen; reference findings are hidden from the hunting agent.

**Suggested adaptation:** Repeat a small set of known-failure tasks before adopting a model or harness change. Report both any-run success and per-task consistency. Test the filter's false negatives as well as report volume. [Company evidence and limits](../companies/datadog/research.md#security-hunts-2026).

## November 2026: A Skill Needs a No-Skill Baseline

Uber's [skill evaluation account](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) separates the path taken from the outcome and compares real prompts with and without a skill. Its concurrent-session temporary-file failure illustrates why a clean single-user run can miss operational defects. This is a reported internal case, not proof that every skill improves delivery.

**Suggested adaptation:** Repeat matched runs from isolated states, record skill/model/host revisions, and blind outcome review where practical. Treat a prescribed tool sequence as a diagnostic unless it is itself a requirement; valid alternative paths must remain possible. Keep cost, outcome and trajectory scores separate. Turn a confirmed failure into a regression, then retest after upgrades. [Evidence limits](../companies/uber/sources.md#s04).

## December 2026: Review Recall Needs a Reference Set

In [GitHub's review evaluation](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/), recall is estimated against issues found by other agents or humans. Separate agents label severity and addressed/ignored outcomes. These observations do not establish a complete defect inventory or downstream correctness. [Source and populations](sources.md#review-ensembles-2026).

**Suggested check:** State how reference defects were obtained, calibrate graders against human-reviewed examples, and keep explicit invalidity feedback separate from ignored comments. Test whether aggregation discards a true finding. Report the final review's quality, cost, latency and triage burden together.

## December 2026: A Green Check Needs the Right Target

Anton Sizikov's [3 December guidance](https://blog.cloud-eng.nl/2026/12/03/harness-engineering-part-4-many-sessions-one-human/) warns that separate worktrees still share ports and external state: Playwright can pass against another session's app if the target URL is wrong. This is practitioner advice, not a measured incident study or verified GitHub-wide workflow. [Source scope](sources.md#session-target-identity-2026).

**Suggested check:** Record the checkout revision, run ID, base URL and fixture/database namespace with each result. Compare the running app's benign instance marker with the expected startup record before browser checks; stop on a mismatch. Demonstrate a relevant check detects a controlled change in the intended instance, rather than trusting the URL alone. Give sessions separate state where practical, or explicitly coordinate shared resources. Retain check artifacts with the tested revision, and verify the combined result after integration. This is our proposed local procedure; a matching marker does not prove every dependency was isolated.

## December 2026: A Specification Is Not a Security Verdict

Clover's [6 December report](https://clover.security/blog/do-frontier-models-improve-ai-security-code-review/) compares security reviews of 27 generated diffs with 68 implemented, planted business-logic flaws. Providing the specification alone did not improve aggregate recall; adding feature-specific threats and countermeasures did. Its worked example includes a reviewer discarding a finding because the unsafe behaviour matched the PRD.

This is **vendor-reported experimental evidence**, not a general model ranking or a production-safety result. Findings are model-graded and counted within the first ten review findings; precision was not measured. Small sample, model/harness differences and grading limits matter. [Protocol, versions and caveats](sources.md#security-review-context-2026).

**Our adaptation:** carry reviewed threats and expected countermeasures into the review packet, with independent checks of what the code actually enforces. Compare diff-only, spec-only and spec-plus-threat-review conditions on the same isolated fixtures. Keep the defect reference hidden from the reviewer; measure missed defects, false positives and triage cost separately. A requirement is something to evaluate, not proof that the implementation is correct or safe.

## December 2026: Record Validation Is Not Finding Validation

Cloudflare's [security-audit case](../companies/cloudflare/research.md#december-a-source-check-is-not-a-vote) distinguishes scripted planning/report assembly, model investigation and source-backed checking. Its public default review modes do not run target code. A valid record, a second model's agreement and a reproduced defect are different observations. [Pinned artifact scope](../companies/cloudflare/sources.md#s05).

**Our adaptation:** retain covered and omitted scope, source revision, unresolved prerequisites and actual execution evidence. Test record validation separately from whether a known benign fixture defect is detected. Compare repeated runs; do not report an unexecuted reproduction as confirmed. A baseline can suppress a known finding without resolving it.

## December 2026: Safety Results Do Not Transfer Automatically

The [6 December harness-safety preprint](sources.md#harness-safety-transfer-2026) holds models fixed while changing harnesses across five safety settings. Relative orderings vary by model and task; even prompt/tool effects can reverse. The study does not establish a universally safest harness, and its resource limits and outcome scales differ. This is author-reported experimental evidence, not a production audit.

**Our adaptation:** after a model, system-prompt or tool-interface change, repeat representative benign allowed/denied cases in the intended deployment configuration. Record versions, effective permissions, resource limits, refusals, errors and actual effects separately. Preserve an independent oracle and legitimate-task checks; a refusal is not evidence of an enforced boundary. A small no-difference result does not establish transfer to other tasks or harnesses.

## December 2026: A Correct Patch Does Not Prove the Process

The [8 December process-adherence preprint](sources.md#process-adherence-2026) studies required steps separately from final patch tests. Its experiment covers fourteen mandatory rules in one harness. Test-passing and test-failing groups did not show a significant adherence difference; this is limited experimental evidence, not proof that correctness and process are independent.

**Our adaptation:** choose one consequential local rule, such as reproducing a defect before editing. Record its trigger, required event order and observable evidence separately from the final behavioural result. Mark **not triggered**, **followed**, **violated** or **unknown** explicitly; a rule that never applied is not demonstrated obedience. Use deterministic checks where the event is observable and human review for ambiguous cases. Keep independently agreed acceptance checks protected. Run benign fixtures in disposable states, then repeat after instruction or harness changes. A trace-based process check does not itself enforce permissions.

## December 2026: Validate the Task Oracle and the Score Mix

Uber's [16 December benchmark account](../companies/uber/sources.md#s06) validates held-out tests against the broken base and gold patch before scoring candidates. It reports an ineffective fixture-only test and a solution reachable through Git history. Its composite combines gate pass rate and quality among passing patches; equal scores can hide different outcomes.

**Our adaptation:** on owned disposable tasks, show that the oracle fails for the intended defect and succeeds for an accepted fix. Give the candidate a snapshot without the held-out solution or its history; test that boundary and protect acceptance checks from edits. Keep valid alternative implementations possible. Report failures, passing quality, actual cost and uncertainty separately, with projected or inferred results labelled. A private corpus is not proof against training contamination; a model judge is not independent correctness evidence. These checks adapt one reported internal benchmark, not a general model ranking.
