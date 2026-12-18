---
title: "Production Patterns"
parent: "Agent Architecture Patterns"
nav_order: 4
last_updated: '2026-12-18'
last_read: null
status: unread
---

# Production Patterns: Lessons from Shipping Agents at Scale

{: .hook }
> **Theory tells you which patterns exist. Production tells you which ones survive — and the list is shorter than you'd think.**
>
> The hardest lessons from Anthropic, Stripe, Cursor, and Claude Code's leaked architecture aren't in any pattern document.

**In short:**
- **The problem:** Agent systems fail in predictable ways — context drift during unmanaged long-running work, cascading errors without verification gates, tool output flooding, and over-delegation that costs more than it saves.
- **The idea:** Hard-won lessons from teams who've shipped agent systems at scale: what worked, what failed, and what nobody warned them about.
- **How it works:** Orchestrator-worker with parallel execution + explicit effort budgets + rainbow rollouts for long-running agents + tracing for decisions (not just tool calls).
- **The result:** The best production agent systems aren't fully agentic — they're hybrids where deterministic steps handle the predictable work and agents handle the reasoning.

{: .aha }
> **The engineering around the model matters as much as the model itself** — Claude Code's advantage is context engineering and tool design, not raw model capability.

{: .try-it }
> Run your production agent system against the 8-item checklist at the bottom of this page. Which items are missing? Each gap is a failure mode waiting to happen at the worst possible time.

---

## Deep dive

Theory tells you which patterns exist. Production tells you which ones survive. This page collects hard-won lessons from teams running agent systems in production — what worked, what failed, and what nobody warned them about.

---

## Anthropic: Multi-Agent Research System

Anthropic published the most detailed account of a production multi-agent system in 2026. Their research system uses an orchestrator-worker pattern with Claude Opus as lead and Claude Sonnet as subagents.

**What worked:**
- Multi-agent outperformed single-agent by 90.2% on their internal evaluation
- Parallel execution reduced research time by ~90% vs. serial spawning
- Token usage explains 80% of performance variance — more tokens (via parallel agents) = better results
- Extended thinking (scratchpads) for both lead and subagents improved reasoning quality

**What they learned the hard way:**
- **Effort scaling is hard.** Agents struggle to judge appropriate effort. The fix: embed explicit effort budgets in prompts ("simple fact-finding: 1 agent, 3-10 calls; complex research: 10+ subagents")
- **Statefulness creates fragility.** Long-running agent processes cascade failures from minor issues. Solution: checkpoint systems enabling resumption from failure points, not from scratch.
- **Debugging non-deterministic systems requires tracing.** Production monitoring must track decision patterns and interaction structures. Traditional logging isn't enough.
- **Deployment requires rainbow rollouts.** Standard rolling deployments break running agents when the underlying code changes. Rainbow deployments keep the old version running for in-flight tasks.
- **Multi-agent is expensive.** ~15x more tokens than chat interactions. Only justified when the task value exceeds the compute cost. Poorest fit: coding tasks (limited parallelization) and highly interdependent work.

---

## Stripe: Minions (Blueprints + Toolshed)

Stripe's one-shot coding agents use "blueprints" — hybrid workflows that mix deterministic nodes (lint, push, test) with free-running agent loops (covered in TL;DR Dev, March 2026).

**Key innovations:**
- **Blueprints as hybrid workflows.** Not everything needs to be agentic. Deterministic steps (formatting, linting, testing) are faster and more reliable than agent-driven equivalents. Only the reasoning-heavy steps need agent loops.
- **Toolshed MCP server.** A centralized MCP server with 500+ shared tools across all agents. Rather than each agent carrying its own tools, they share a common registry. This standardizes tool behavior and reduces per-agent context overhead.
- **One-shot execution.** Agents receive a task and complete it in a single run — no back-and-forth with humans. This forces the task description to be comprehensive upfront (essentially plan-and-execute).

**Lesson:** The best agent systems aren't fully agentic. They're hybrids where deterministic steps handle the predictable work and agents handle the reasoning. Trying to make everything agentic is more expensive and less reliable.

---

## Cursor: Dynamic Context Discovery

Cursor's approach to context management (published January 2026, discussed on HN) is the most detailed production implementation of just-in-time loading.

**Five techniques:**
1. Long tool outputs written to files, not truncated — agents retrieve what they need via `tail`/`grep`
2. Chat history saved to files for recovery after context window summarization
3. Skill descriptions listed minimally — full details discovered via search when relevant
4. MCP tool descriptions synced to folders, loaded on demand — **46.9% token reduction** in A/B tests
5. Terminal outputs written to filesystem for selective retrieval

**Lesson:** Everything to disk, load only what's needed. This principle applies to any agent system — the filesystem is the most reliable context store, and progressive discovery beats static loading.

---

## Claude Code: Leaked Architecture

When Anthropic's Claude Code internals were accidentally exposed in April 2026 (covered in TL;DR AI), analysis revealed production-grade implementations of several patterns:

- **Three-layer memory architecture** solving context entropy
- **Forked subagents** for parallel processing "without contaminating the main execution loop" — orchestrator-worker in action
- **File-read deduplication** to reduce context bloat — a form of observation masking
- **Specialized utilities** (Grep, Glob, LSP) for efficient repository navigation — domain-specific tools outperform generic ones
- **Structured session memory management**

**Lesson:** The engineering around the model matters as much as the model itself. Claude Code's advantage isn't model capability — it's the context engineering, tool design, and agent architecture layered on top.

---

## Common Production Failure Modes

These failures appear across organizations, regardless of which agent framework they use:

**1. Context drift in long sessions.** Watch for repeated work, contradictory changes and missed requirements; choose checkpoints from observed drift, context pressure and coherent task boundaries. Anthropic’s [long-running agent account](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) describes incremental work and durable handoffs, not a universal 35-minute failure threshold. Preserve verified state before compacting or starting a fresh session. See [context-drift guidance](../context-engineering/agentic-dev.md).

**2. Cascading errors in multi-agent systems.** One agent makes a wrong decision, and downstream agents build on it. Without verification gates between phases, the error compounds. Fix: quality gates, human checkpoints at phase boundaries, automated tests between steps.

**3. Tool output flooding.** Agents call tools that return massive outputs (full test suites, large file reads, verbose logs), filling the context window with noise. Fix: observation masking, truncation, progressive retrieval.

**4. Over-delegation.** Splitting work across too many agents creates coordination overhead that exceeds the time savings. The overhead of managing 10 agents can be worse than one agent working sequentially. Fix: start with the minimum number of agents, add only when there's a clear independence-based justification.

**5. Loss of system comprehension.** As Osmani warns: when humans can't understand what agents built, they can't maintain it. High-autonomy systems that make architectural decisions without human review create technical debt that's invisible until something breaks. Fix: mandatory human review of architectural decisions, regardless of autonomy level.

**6. The "AI coding is gambling" trap.** Without structure, using agents becomes a slot machine — keep re-rolling until you get output that looks right. The fix is the subject of this entire learning program: context engineering, specs, plans, patterns, and verification.

---

## Production Engineering Checklist

Before deploying an agent system:

- [ ] **Pattern chosen deliberately** — not defaulting to the most complex option
- [ ] **Context management designed** — compaction strategy, tool output limits, memory schema
- [ ] **Verification gates in place** — tests, human checkpoints, quality metrics
- [ ] **Failure recovery planned** — checkpoints for long tasks, graceful degradation
- [ ] **Cost model understood** — token usage per task, multi-agent multiplier budgeted
- [ ] **Observability deployed** — tracing for agent decisions, not just tool calls
- [ ] **Human escalation paths defined** — when should the agent stop and ask?
- [ ] **Deployment strategy handles long-running agents** — rainbow/canary, not hard cutover

---

## Enterprise Context: Thoughtworks Analysis, June 2026

Birgitta Boeckeler's Thoughtworks report (Martin Fowler's site, June 16, 2026) documents how large regulated organizations differ from cloud-native teams when adopting agentic development — and where the patterns converge.

**What the analysis found:**

The core patterns described above (orchestrator-worker, verification gates, context management) also apply in enterprise settings. Approval cadence depends on the actual regulatory obligations, data sensitivity and configured authority. Enterprise status alone does not establish a universal human gate: the [Claude Ship example below](#november-2026-pr-repair-approval-and-merge-are-different-powers) permits different approval policies. Inspect the organisation’s controls rather than inferring them from its size.

Teams that front-loaded context engineering — AGENTS.md files, architectural fitness functions, domain-specific instruction schemas — saw larger gains than those relying on ad-hoc prompting. The gap was steeper than in cloud-native environments, likely because enterprise codebases carry more implicit domain knowledge that has never been written down. Agents amplified that gap: well-documented codebases got significantly better results; underdocumented ones saw agents confident and wrong.

**The orchestration tax is steeper in enterprises.** More reviewers, more approval gates, more stakeholders each holding the GIL on architectural decisions. The same fix applies — scale fleet to your review rate — but the review rate ceiling is lower in regulated environments.

**The "broken rhythm" finding.** Intensive agent sessions are more mentally exhausting than manual coding because the human remains the primary quality gate for a higher volume of output. ClickHouse found this; Boeckeler's enterprise analysis found the same pattern. The solution isn't to reduce autonomy — it's to invest in the artifacts (specs, ADRs, fitness functions) that make review faster without making it shallower.

---

For sources and further reading, see [sources.md](./sources.md).

## October 2026: Identity and Delivery Infrastructure

LangChain's [company harness account](https://www.langchain.com/blog/components-building-company-harness) (October 24) adds deployment concerns beyond the model loop: user-facing channels, caller versus service identity, shared versus private memory, sandboxed execution, and scheduled or event-driven runs. These are lessons from its internal agents, not a mandatory product stack.

**Proposed team exercise:** Name the principal used for each external action and the owner of each memory record. For background jobs, test expired permissions, duplicate delivery, cancellation, and audit attribution. A user's authorisation does not imply that every integration holds the credentials needed to execute it.

Anthropic's [source-control case study](https://www.anthropic.com/research/redesigning-source-control) (October 13, updated October 15) describes tooling strain under unusually high change volume. It explicitly recognises that Git remains suitable for most repositories. The useful leadership question is where review, CI, or integration is now limiting delivery—not whether to copy its infrastructure.

**Try it:** Add review wait, CI queue time, integration failures, and rework to the week-four recommendation. More generated code or PRs is not itself evidence of better outcomes.

## October 2026: Detect Before Delegating CI Repair

PostHog's [28 October DevEx account](https://posthog.com/blog/self-driving-ci) reports deterministic detectors for flaky checks, broken default-branch workflows and duration regressions, followed by agent investigation and proposed PRs. This is reported team use, not evidence of unattended merge authority or a controlled productivity gain.

**Suggested adaptation:** Start with one reproducible CI signal, preserve its evidence, cap repair attempts and retain merge checks. [Cached company findings](../companies/posthog/sources.md#s06).

## November 2026: PR Repair, Approval and Merge Are Different Powers

Anthropic's [Claude Ship announcement](https://claude.com/resources/articles/introducing-claude-ship) (23 November) separates review findings, PR Steward's corrective commits and Claude Approvals' policy decisions. The [documentation](https://code.claude.com/docs/en/claude-ship), inspected 25 November, says Steward is designed not to approve or merge. An approval policy blocks merging only when GitHub requires its check; observe mode normally reports without enforcing. Auto-merge or a merge queue can merge without a person if the configured policy permits that.

**Suggested rollout check:** Trace who may push, approve and merge separately. Before changing automation, inspect actual branch rules, required checks, policy mode and spend limits. Keep a disposable failing-check example that must remain unmergeable. This is documented product behaviour, not an independently tested deployment or evidence about every Anthropic/customer team. No service was enabled here.

## November 2026: Partial Output Is Not Completion

[Pydantic AI v2.77.0](https://github.com/pydantic/pydantic-ai/releases/tag/v2.77.0), released 27 November, fixes a misleading stream state. For Anthropic, Google and OpenAI Responses, a stream ending before its provider terminal event now leaves the final response `incomplete`. The [merged patch](https://github.com/pydantic/pydantic-ai/pull/14086) reports state only: it does not automatically raise or retry. Chat Completions and other adapters are outside this fix's scope.

**Suggested recovery check:** In a disposable fixture, cut a response after visible text but before its terminal event. Preserve the partial output, record completion state separately, and inspect any tool effects before deciding whether to retry. Also test normal completion and a provider refusal: receiving a complete response does not mean the task succeeded. This is a local adaptation of inspected code/release evidence, not a reproduced integration or a guarantee about every SDK. [Source scope](sources.md#stream-completion-2026).

## December 2026: Identity Also Needs an Audience

LangChain's [8 December persistent-agent account](https://www.langchain.com/blog/building-persistent-agents) reports that its GTM agent enables personal email tools in DMs but disables them in shared channels. It distinguishes user-initiated work from service-identity background work, and says cancelling one run is insufficient when another trigger can wake the agent. These are reported design and product capabilities, not independently verified security results or a coding-team deployment. [Evidence scope](sources.md#persistent-agent-authority-2026).

**Our coding adaptation:** for a selected shared or persistent coding agent, record the caller, service identity, audience and allowed destinations with each action. On a disposable fixture, change from a private session to a shared one, revoke the caller's permission, then verify private data stays inaccessible through every active tool path. Include previously loaded context and saved memory in that test; hiding a tool does not remove data already in the thread. Check current policy at execution, including delayed work. Document how to stop active and queued runs and prevent future triggers from restoring unwanted activity. Confirm both a benign denial and continued authorised work; a shorter tool list or cancelled request alone is not that evidence.

## December 2026: Recovery and Release Authority Differ

Uber's [Vibe account](../companies/uber/sources.md#s05) separates staging/browser checks, ordinary version recovery, graduated main-branch releases and confirmed delete/transfer requests. It reports an internal employee-app platform, not a universal delivery policy or independently tested security result.

**Our adaptation:** record the release path for this app, not an assumed company-wide gate. Test a staging failure, restoration and a withheld/expired synthetic destructive request independently. Observe both the forbidden effect and continued authorised work. A recovery mechanism does not grant permission to perform an action.

## December 2026: A Review Window Is Not Activation

Microsoft Digital's [corporate-tenant case](../companies/microsoft/sources.md#s04) separates an agent's recommendation, policy-owner decisions and operational readiness. Eligible requests can move ahead without formal sign-off after a bounded review window, but active stops and required configuration checks still matter. Its unclear-description audit led to clarification checks. This is a reported internal process, not audited enforcement or a universal release policy.

**Our adaptation:** record which releases qualify, who can stop or constrain them, what evidence starts the review clock and what proves activation. Keep recommendation rates and review timing separate from deployed outcomes. Simulate an ineligible request, a policy stop and incomplete readiness in a disposable fixture before using automation. Never copy a 24-hour deadline as permission to release.
