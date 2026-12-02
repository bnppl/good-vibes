---
title: "Multi-Agent Patterns"
parent: "Agent Architecture Patterns"
nav_order: 2
last_updated: 2026-12-02
last_read: null
status: unread
---

# Multi-Agent Patterns

{: .hook }
> **Extra agents need a measured payoff.**
>
> Anthropic reported substantial gains and higher token use on its research workload. Those results do not establish a universal coding-agent improvement or cost multiplier.

**In short:**
- **The problem:** Teams add agents as a reflex for complexity, then discover coordination overhead costs more than parallelization saves.
- **The idea:** Five patterns — Orchestrator-Worker, Pipeline, Parallel, Hierarchical, Swarm — each with a specific use case and a specific failure mode.
- **How it works:** Orchestrator-Worker coordinates separate tasks; Pipeline suits fixed stages; Parallel needs task independence; Hierarchical adds decomposition; Swarm adds coordination complexity. These are design choices, not a deployment-share ranking.
- **The result:** Establish a single-loop baseline. Add separate agents for measured context, parallelism, verification, or permission needs, and compare end-to-end outcomes.

{: .aha }
> **Multi-agent is a cost, not a feature** — justify it by what parallelism enables (independent subtasks, context limits, specialization), not by how it sounds.

{: .try-it }
> List one task you're running with multiple agents. Could a single agent with a well-managed context window do the same job? If yes — and there's no parallelism to exploit — consolidate. The simplest system that works is the right system.

---

## Deep dive

When a single agent isn't enough — because the task is too large for one context window, requires parallel work, or benefits from specialized expertise — you split across multiple agents. This page covers the coordination patterns that determine how those agents work together.

---

## Orchestrator-Worker (Hub and Spoke)

A central orchestrator receives the task, decomposes it, and dispatches subtasks to worker agents. This guide has not established a representative deployment-share estimate for the pattern.

**How it works:**
1. Orchestrator analyzes the request and breaks it into subtasks
2. Each subtask is dispatched to a specialized worker with a clean context window
3. Workers execute independently and return distilled results
4. Orchestrator synthesizes results and determines if more work is needed

**Anthropic's production implementation.** Their multi-agent research system uses Claude Opus as the lead agent and Claude Sonnet as subagents. Key finding: the multi-agent system outperformed single-agent Claude Opus by 90.2% on internal research evaluations. Token usage alone explains 80% of performance variance — parallel subagents multiply reasoning capacity without sequential bottlenecks. Parallel execution reduced research time by ~90% versus serial subagent spawning.

**Critical success factors from Anthropic's experience:**
- Explicit delegation — each subagent needs a detailed objective, output format, tool guidance, and clear task boundaries. Vague instructions cause duplication.
- Effort budgets embedded in prompts — simple tasks: 1 agent / 3-10 tool calls; complex research: 10+ subagents with divided responsibilities.
- Extended thinking for both lead agent (planning) and subagents (post-tool evaluation).

**Coding-specific comparison:** Treat the number and specialisms of agents as experimental choices. Review interfaces, integration checks, total cost, and human review effort. A separate reviewer can help, but its agreement with the implementer is not independent evidence that the result is correct.

This is the pattern behind Claude Code's forked subagents, Augment Intent's Coordinator/Implementor/Verifier, and Factory Droids' task pipeline.

---

## Pipeline (Sequential Chain)

Agents are arranged in a fixed sequence — the output of one becomes the input of the next. Like an assembly line.

**How it works:**
1. Agent A processes the input and produces output A
2. Output A becomes the input for Agent B
3. Agent B produces output B, which feeds Agent C
4. And so on until the final agent produces the result

**When pipeline works well:**
- Highly structured, repeatable workflows where the order is fixed
- Tasks with clear phase boundaries (research → design → implement → test)
- Situations where each phase requires different expertise or context

**When pipeline struggles:**
- Dynamic tasks where the order should change based on intermediate results
- Tasks where early agents need feedback from later agents
- Situations where parallelization would significantly reduce latency

MetaGPT is the clearest implementation: Product Manager → Architect → Project Manager → Engineer, each producing structured artifacts that feed the next phase. GPT Pilot uses a similar pipeline with its Product Owner → Architect → DevOps → Tech Lead → Developer sequence.

The pipeline pattern shares state through a common workspace — typically files on disk or a shared session state. Agents communicate by writing structured artifacts, not by passing raw context.

---

## Parallel (Fan-Out / Fan-In)

Multiple agents work simultaneously on independent subtasks, with results merged afterward.

**How it works:**
1. A coordinator identifies independent subtasks
2. All subtasks are dispatched simultaneously
3. Agents execute in parallel with no coordination between them
4. Results are collected and merged by an aggregator

**The independence requirement is strict.** If Agent B needs to know what Agent A decided, they can't truly run in parallel. Dependencies between parallel agents are the most common source of multi-agent failures — agents make incompatible decisions because they can't see each other's work.

**When parallel works well:**
- Independent file changes in a codebase
- Research across multiple sources
- Running the same analysis with different parameters
- Any task where subtasks share no state

**When parallel fails:**
- Tasks with hidden dependencies (two agents both modify the same config file)
- Work requiring coordination on shared interfaces
- When the merge/aggregation step is as complex as the original task

The parallel pattern is often combined with pipeline — run parallel searches first, then sequentially aggregate and synthesize. Google Cloud's ADK documentation calls this the most common production pattern for research and analysis tasks.

---

## Hierarchical (Multi-Level)

A tiered structure where higher-level agents supervise teams of lower-level workers. This is orchestrator-worker extended to multiple levels.

**How it works:**
- Top-level orchestrator breaks work into major workstreams
- Mid-level coordinators manage teams of workers for each workstream
- Workers execute specific tasks
- Results flow back up the hierarchy

**When hierarchical makes sense:**
- Very large tasks that can't be decomposed into a flat set of subtasks
- Work requiring different management granularities (architecture vs. implementation vs. testing)
- Teams of agents where domain boundaries are clear

**Osmani's coding-specific observation:** Feature leads can spawn their own specialists, creating 3+ levels of decomposition without fragmenting any single agent's context window. This mirrors real organizational structure — and shares its failure modes (communication overhead, misaligned goals between levels, slow escalation paths).

The risk with hierarchical systems is coordination cost. Each level adds latency and token overhead. Only justify the complexity when the task genuinely requires it.

---

## Swarm (Decentralized)

Agents operate autonomously with no central coordinator, communicating peer-to-peer.

**How it works:**
- Agents self-organize around tasks
- Communication is direct between agents, not mediated by a coordinator
- No single point of failure or bottleneck

**Terminology:** A product called a “swarm” may still include a coordinator. Check the actual communication and merge topology before classifying it as decentralised. This guide has not established a representative production-adoption estimate.

**When to investigate decentralised coordination:**
- Very large-scale tasks where a single coordinator becomes a bottleneck
- Systems that need fault tolerance (no single point of failure)
- Tasks where agents need to dynamically self-organize based on emerging requirements

Compare coordination choices on your workload rather than assuming one pattern wins across production systems.

---

## Choosing a Pattern

| Pattern | Best For | Tradeoff |
|---------|----------|----------|
| Orchestrator-Worker | Most multi-agent tasks | Central coordinator can become bottleneck |
| Pipeline | Structured, repeatable workflows | Rigid — can't adapt order dynamically |
| Parallel | Independent subtasks, research | Strict independence requirement; merge complexity |
| Hierarchical | Very large, multi-domain tasks | Coordination overhead at each level |
| Swarm | Distributed ownership worth testing | Coordination without a coordinator is hard |

**Suggested starting point:** Establish a single-agent baseline. For independent work, compare a small orchestrator-worker setup; for a fixed sequence, try a pipeline. Add hierarchy only for a demonstrated decomposition need. These are heuristics, not measured deployment shares.

---

## Anti-Patterns

**Starting with multi-agent when single-agent suffices.** Anthropic’s research-system token use is not a universal multiplier for coding teams. Only split when the task genuinely requires it — independent subtasks, context window limits, or specialized expertise.

**Unmanaged dependencies between "parallel" agents.** If agents share state, they're not truly parallel. Missing file-locking mechanisms and merge conflicts kill velocity in multi-agent coding setups (Osmani).

**Vague delegation.** "Handle the frontend" is not a task description. Workers need exact objectives, file boundaries, output format, and success criteria. The quality of sub-agent work is directly proportional to the quality of the delegation.

**No verification layer.** Multi-agent systems amplify errors at inhuman scale. Without quality gates between phases, small mistakes compound across parallel agents into incoherent output. "If you lose understanding of your own system, you have lost the ability to fix it" (Osmani).

---

For sources and further reading, see [sources.md](./sources.md).

## October 2026: Fold Coupled Specialists into Skills

Anthropic's [October 22 guidance](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) describes enterprise deployments where one loop with progressively loaded skills and tools reduced handoff losses. This is practitioner evidence, not a controlled finding that one agent always wins. *(covered in TL;DR Dev, October 2026)*

**Try it:** Replace one tightly coupled specialist with a skill and tools, keeping model, tasks, and budget fixed. Inspect which individual tasks regress, not only the average score. Preserve separate agents for independent parallel work, useful verification, enforced permission separation, or measured context pressure. Keep deterministic access controls when simplifying orchestration. See [agent evaluation](../verification/agent-evaluation.md).


## November 2026: A Solo Winner May Be a Poor Teammate

Replit's [19 November benchmark](https://frontier.replit.com/throwing-headcount-at-the-problem/) compares six models at 1/8/16/32 agents over two-hour optimisation runs. On NumPy, Opus 5.5 improved workload runtime 3.7× solo versus 18.9× with 32 agents; GPT-6.2 Astra's larger teams regressed below its solo score on three reported codebases. These are vendor-reported runtime gains, not developer-productivity or equal-compute gains. Four libraries are analysed; team size increases resources. Replication and uncertainty are not established here. *(covered in TL;DR AI, November 2026)*

**Suggested experiment:** Keep model, task and acceptance checks fixed; compare a small team against one agent under explicit time and cost budgets. Record ownership collisions, coordinator backlog, merge failures and review effort. Repeat before choosing a topology. See [evaluation](../verification/agent-evaluation.md) and [protected performance checks](../verification/test-the-tests.md#november-2026-protect-performance-measurement).

## December 2026: Agreement Can Hide a Miss

GitHub's [30 November review-agent account](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) combines complementary reviewers through voting or agentic aggregation. Voting can suppress a valid minority finding; aggregation adds cost and latency. Its 60/84/94-percent illustration assumes independent detection and is not measured production recall. This is vendor-reported product evaluation, not a general rule that more agents win. [Evidence scope](../verification/sources.md#review-ensembles-2026).

**Suggested comparison:** Keep tasks, acceptance criteria and budget visible. Compare one reviewer with a small ensemble, then score the final combined review, including lost minority findings, duplicate reports, false positives and human triage time. Inspect correlated misses rather than equating agreement with correctness. [Evaluation boundary](../verification/agent-evaluation.md#december-2026-review-recall-needs-a-reference-set).
