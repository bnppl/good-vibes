---
title: "Sources"
parent: "Agent Architecture Patterns"
nav_order: 5
last_updated: 2026-12-09
last_read: null
status: unread
---

# Sources: Agent Architecture Patterns

## Essential Reading

**[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)**
Anthropic

The foundational guide to agent design patterns. Covers workflows vs. agents, augmented LLMs, and composable patterns including chaining, routing, parallelization, orchestrator-worker, and evaluator-optimizer. The key principle: "agents can be built with simple, composable patterns."

Most useful for: understanding the building blocks before combining them.

---

**[How We Built Our Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system)**
Anthropic Engineering

The most detailed production account of a multi-agent system. Covers the orchestrator-worker pattern, effort scaling, parallel execution (90% time reduction), and the finding that token usage explains 80% of performance variance. Unusually candid about production engineering challenges (statefulness, debugging, deployment).

Most useful for: anyone building or operating multi-agent systems.

---

**[The Code Agent Orchestra](https://addyosmani.com/blog/code-agent-orchestra/)**
Addy Osmani

Multi-agent patterns specifically for coding: subagents (focused delegation), agent teams (parallel with peer-to-peer messaging), hierarchical subagents (3+ levels). Key insight: "the mechanical work of typing code is being automated. The cognitive work of understanding systems is being amplified." Includes specific warnings about loss of system comprehension.

Most useful for: developers running multi-agent coding workflows.

---

## Strong References

**[AI Agent Design Patterns (Video Series)](https://www.youtube.com/watch?v=GDm_uH6VxPY)**
Google Cloud Tech

Practical walkthrough of single agent, sequential, parallel, orchestrator, loop/critique, and agent-as-tool patterns with code examples using Google's ADK. Clear, visual, and implementable.

Most useful for: visual learners who want to see patterns in action.

---

**[Choose a Design Pattern for Your Agentic AI System](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system)**
Google Cloud Architecture Center

Decision framework for selecting agent patterns based on task characteristics. Covers single agent, multi-agent, and hybrid patterns with clear criteria for when to use each.

Most useful for: decision-making when choosing a pattern for a specific task.

---

**[Five Levels of AI Coding Agent Autonomy](https://www.swarmia.com/blog/five-levels-ai-agent-autonomy/)**
Swarmia

The clearest articulation of the autonomy spectrum for coding agents. Five levels from inline assistance to fully autonomous, with the argument that Level 2 (plan-level approval) is the right default for most professional work.

Most useful for: calibrating how much autonomy to give your agents.

---

**[Measuring Agent Autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)**
Anthropic Research

Academic framework for quantifying agent autonomy. Argues that autonomy should expand based on demonstrated reliability, not assumed capability.

Most useful for: teams building governance frameworks around agent deployment.

---

**[15 Agentic AI Design Patterns You Should Know](https://aitoolsclub.com/15-agentic-ai-design-patterns-you-should-know-research-backed-and-emerging-frameworks-2026/)**
AI Tools Club

Comprehensive catalog of 15 patterns with research backing. Goes beyond the core 4-5 patterns to cover emerging frameworks. Good reference when the standard patterns don't fit your use case.

Most useful for: exhaustive reference of what patterns exist.

---

## Deeper Reading

**[Agentic AI: Architectures, Taxonomies, and Evaluation](https://arxiv.org/html/2601.12560v1)**
Academic survey

Formal taxonomy of agent architectures with evaluation frameworks. Covers the theoretical underpinnings of why certain patterns work better for certain tasks.

Most useful for: researchers and people wanting formal grounding.

---

**[Multi-Agent AI Architecture Patterns for Enterprise](https://www.augmentcode.com/guides/multi-agent-ai-architecture-patterns-enterprise)**
Augment Code

Enterprise-focused guide to multi-agent patterns. Covers orchestrator-worker, pipeline, and hierarchical patterns with attention to enterprise concerns (cost, security, governance).

Most useful for: enterprise teams evaluating multi-agent adoption.

---

**[AI Agent Architecture: Build Systems That Work in 2026](https://redis.io/blog/ai-agent-architecture/)**
Redis

Practical guide connecting agent patterns to infrastructure. Covers how state management, caching, and persistence shape agent architecture decisions.

Most useful for: infrastructure engineers supporting agent systems.


## November 2026 refresh

[Throwing Headcount at the Problem](https://frontier.replit.com/throwing-headcount-at-the-problem/) — Replit research team, published 19 November; inspected 23 November 2026. Vendor benchmark account; methods, results and limitations read, not independently reproduced. Supports the [coordination update](multi-agent.md#november-2026-a-solo-winner-may-be-a-poor-teammate). The reported experiment dates and repeated-run uncertainty are not established by this inspection.

## November 25, 2026: Separate PR Powers

- [Introducing Claude Ship](https://claude.com/resources/articles/introducing-claude-ship), Anthropic, published 23 November 2026; inspected 25 November. Announcement and [official documentation](https://code.claude.com/docs/en/claude-ship) inspected; living documentation revision not established. Supports the distinction between review, repair, approval and GitHub merge enforcement. Vendor capability documentation, not independent testing or a company-wide adoption study. No productivity figures or customer testimonials promoted into outcomes. *(covered in TL;DR Dev/AI, November 2026)*

<a id="stream-completion-2026"></a>

## November 29, 2026: Stream State and Recovery

[Pydantic AI v2.77.0](https://github.com/pydantic/pydantic-ai/releases/tag/v2.77.0), published 27 November (release commit shown as `435f94c`); inspected 29 November. [PR #14086](https://github.com/pydantic/pydantic-ai/pull/14086), merged 27 November: read contract, migration warning, adapter/continuation diff and visible Anthropic regression test. Its main three-provider test file did not fully render; mocked-transport coverage is described by the maintainer, not independently executed here. No installation, production reliability estimate or company-wide practice is inferred.

## November 30, 2026: Remove the stale timer

Re-read Anthropic's [context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (29 September 2025) and [long-running harness](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) (26 November 2025) accounts on 30 November. Neither inspected article establishes the production page's attributed universal 35-minute threshold. Removed that unsupported number and aligned it with existing task/behaviour-based checkpoint advice. These are historical sources, not new 2026 experiments.

## December 2, 2026: Review Aggregation

The [dated review-ensemble register](../verification/sources.md#review-ensembles-2026) records the source, populations and limits behind the [coordination example](multi-agent.md#december-2026-agreement-can-hide-a-miss). Keep product evaluation separate from a company's general engineering workflow.

## December 9, 2026: Persistent Work Retains Authority Boundaries

<a id="persistent-agent-authority-2026"></a>

### Building Persistent Agents

- **Authors:** Sydney Runkle, Victor Moreira, Harrison Chase and Nathan Drezner. [Primary account](https://www.langchain.com/blog/building-persistent-agents), published **8 December 2026**, inspected **9 December**.
- **Scope inspected:** Public article, including multiplayer context, caller/service identity, durable runtime, gateway governance and shutdown sections. No deployment, credential, enforcement or cancellation test was executed.
- **Reported case:** LangChain's GTM agent exposes personal email actions in DMs but not shared channels. This is a product-agent/team account, not a software-development workflow or evidence about all LangChain users.
- **Design guidance:** Reconfigure context for the current caller; enforce permissions at the action boundary. Separate user-owned credentials from service identity. An always-on agent can wake after one run is cancelled, so shutdown must address pending work and subsequent triggers.
- **Limits:** Vendor-authored architecture/product guidance, not independent security validation or an effectiveness study. Middleware/tool visibility alone does not prove enforcement. Persistence of agent state does not establish application-data durability or rollback of external effects. Our disposable coding-agent test is a separate adaptation.
- **Used in:** [Production patterns](production.md#december-2026-identity-also-needs-an-audience), main Card 15 and the conditional shared/persistent-agent checks in bootstrap recipe context-3.
