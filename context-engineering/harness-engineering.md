---
title: "Harness Engineering"
parent: "Context Engineering"
nav_order: 10
last_updated: 2026-12-12
last_read: null
status: unread
---

# Harness Engineering

{: .hook }
> **Agent = Model + Harness.**
>
> The runtime around the model: tools, feedback, state and enforced boundaries. Evaluate which procedures help on your tasks.

{: .in-short }
- **Prompt engineering** (2024) optimizes wording. **Context engineering** (2025) optimizes information. **Harness engineering** (2026) optimizes the environment.
- **The formula:** The harness is everything around the model — constraints, tools, verification loops, observability, permissions. The model provides raw intelligence; the harness makes that intelligence reliable.
- **The evidence:** OpenAI built 1M lines of production code with zero human-written lines, using a strict harness (Feb 2026). LangChain gained 13.7 benchmark points changing only the harness, not the model (Feb 2026). Stanford/MIT Meta-Harness automated harness optimization, achieving +4.7 IMO math points across 5 models (Mar 2026).

## The Three Phases

| Phase | Era | Core Discipline | What It Entails | Limitation |
|---|---|---|---|---|
| 1. Prompt Engineering | 2023–2024 | Language | Crafting the right words to get the right output | Works for single-turn, fails at multi-step |
| 2. Context Engineering | 2025 | Information | Managing what the model sees, in what order, at what resolution | Still probabilistic — no guarantees |
| 3. Harness Engineering | 2026 | Environment | Building deterministic guardrails, verification loops, and runtime constraints around the model | Requires upfront investment |

{: .aha }
> **You can't prompt or context your way to reliability.** At some point you need enforcement, not advice. A CLAUDE.md saying "don't delete production tables" is a suggestion. A hook that blocks `DROP TABLE` covers the paths it intercepts. Pair it with restricted database credentials, execution isolation, and network controls; test alternative access paths. It is not a general guarantee against data loss.

## The 5 Layers of a Production Harness

Faros.ai's 2026 framework, corroborated by OpenAI, Anthropic, and LangChain, identifies five layers:

### 1. Tool Orchestration
Which tools the agent can invoke, when, and with what permissions. Intent-based tool selection (only load relevant tools per step), sandboxed execution, and deterministic command validation.

### 2. Verification Loops
The agent checks its own work. Tests, linters, type checkers run automatically. Output is compared against a spec or acceptance criteria before it reaches a human. LangChain's deepagents-cli uses self-verification + tracing for their 26% improvement.

### 3. Context & Memory
Progressive disclosure across sessions. A "Director's Journal" (Slack Engineering) for structured long-run memory. Compression strategies for multi-hour sessions. Relevant context loaded per sub-task, not all at once.

### 4. Guardrails
Deterministic pre/post-execution hooks. PreToolUse hooks block dangerous commands before they run (not after, not "the model should know better"). File system sandboxes. DORA report found higher AI adoption correlates with deployment instability — guardrails are the remediation.

### 5. Observability
Tracing every agent action: tool calls, model decisions, context state at decision time. Not just "what went wrong" but "what did the agent see when it made that decision?" Metrics: cost per merged PR, time-to-merge, review velocity relative to PR size.

## Key Findings from 2026

**OpenAI's Codex experiment (Feb 2026):** A team of 3–7 engineers built a product with 1M+ lines of code — application logic, tests, CI, docs, observability — all written by agents. The constraint of "no manual code" forced them to build the harness. Their conclusion: *"Early progress was slower than expected, not because [the model] was incapable, but because the environment was underspecified."*

**LangChain's harness-only improvement (Feb 2026):** Their coding agent went from Top 30 to Top 5 on Terminal Bench 2.0 (52.8% → 66.5%). They changed nothing about the model — only the system prompt, tools, and middleware.

**Anthropic's containment work (Mar–Jun 2026):**
- "How we contain Claude across products" (Jun 2026) — blast radius containment as a harness design problem
- "Harness design for long-running application development" (Mar 2026) — patterns for multi-hour agent sessions
- "Effective harnesses for long-running agents" (Nov 2025) — the precursor that defined the category

**Martin Fowler on harness engineering (Apr 2026):** Formalized the discipline at the architectural level, mixing deterministic rules (linting, module boundaries) with LLM-based checks to keep agents aligned.

## How It Connects to Context Engineering

Harness engineering doesn't replace context engineering — it sits on top of it. Context engineering provides the information layer; harness engineering provides the enforcement layer.

- **Context engineering says** "here's the relevant code, here's the style guide"
- **Harness engineering says** "and if you violate the style guide, the PR won't merge"

Progressive disclosure, compression, and instruction files (all context engineering concepts) are the *input* to a harness. The harness adds verification, guardrails, and observability as the *feedback* layer.

{: .try-it }
> Add one deterministic guardrail to your agent pipeline this week. A tested hook plus restricted database permissions in a disposable environment. A CI check that runs a linter on every agent-generated PR. Start with enforcement, not advice — that's the harness mindset.

## Cross-References

- [Foundations](foundations.md) — the OS/CPU/RAM mental model: harness engineering is the OS kernel
- [Agentic Development](agentic-dev.md) — harness patterns for coding agents: CLAUDE.md as Layer 1, hooks as Layer 2+
- [Tool Layer](tool-layer.md) — tool design is a subset of harness design; intent-based tool selection belongs here
- [Verification](../verification/index.md) — the verification section covers agentic TDD, contract testing, and fitness functions — all harness concepts
- [Agent Patterns](../agent-patterns/index.md) — multi-agent coordination is a harness orchestration problem

---

## Learn on the go

- **Course:** [Learn Harness Engineering — WalkingLabs](https://walkinglabs.github.io/learn-harness-engineering/en/) *(2026, free)*. The structured course version of this page — synthesizes the OpenAI and Anthropic material into exercises, with a minimal harness template to copy.
- **Podcast/Video:** [The AI Native Dev — harness engineering at AI Native DevCon London 2026](https://ainativedev.io/podcast) *(June 2026)*. Lopopolo (OpenAI) on going from 3.5 to 70 PRs per engineer per week by inverting spec-driven development and engineering the harness instead — the discipline this page defines, reported from the largest deployment discussing it publicly.
- **Read (short):** [AI Native DevCon Day 1: Making AI Agents Ready for Enterprise](https://dev.to/tessl/ai-native-devcon-day-1-making-ai-agents-ready-for-enterprise-1e50) *(June 2026)*. Conference recap covering the harness talks — useful map of who is doing what in this space right now.

## Evaluate the boundary and the feedback

Use [agent evaluation](../verification/agent-evaluation.md) to measure whether a harness change improves real tasks. Use [security and containment](../verification/agent-security.md) to distinguish model refusals, hook checks, and environment-enforced access boundaries. Preserve a simple baseline and include review effort and cost.

## December 2026: Test the Presets, Keep the Boundary

The [Freehand v1 preprint](https://arxiv.org/html/2612.02442v1) reports that a shell, editable working transcript and resource feedback outperformed heavier harnesses on its tested frontier-model settings; lower-tier Terminal-Bench 4 comparisons reversed the result. This is author-reported benchmark evidence, not a production-security evaluation or a universal recommendation to remove scaffolding. [Protocol and scope](sources.md#freehand-2026).

**Suggested experiment:** In disposable fixtures, compare the current harness with one procedural simplification at fixed model, task, permissions and budget. Preserve acceptance checks, external audit evidence and consequential-action boundaries. The candidate's editable working memory must not become the authoritative record of whether it passed. Measure final correctness, regressions, review effort and cost before retaining the change. Keep a rollback path; fewer instructions alone do not establish a better system.

## December 2026: Diagnose the Limit Before Changing the Harness

In [The Case for AI Systems Engineering](https://latent.space/p/aisys/) (6 December), swyx proposes four diagnostic bounds: **intelligence** (capability), **efficiency** (time or money), **context** (missing information) and **throughput** (capacity across tasks). This is practitioner framing, not a validated exhaustive classifier or evidence that more agents make work reliable. [Source scope](sources.md#ai-systems-bounds-2026).

**Our adaptation:** label the suspected bottleneck from a trace, then change one variable on a fixed task. A missing repository fact suggests a retrieval check; a rate-limited run needs capacity evidence before another prompt rewrite. Record correctness, review effort, elapsed time and cost. Recheck the diagnosis after improvement: the constraint may move. Keep acceptance checks, permission boundaries and independent evidence throughout.

## December 2026: Retest the Deployed Combination

Capability gains and safety behaviour need separate evidence. A [6 December preprint](../verification/sources.md#harness-safety-transfer-2026) reports model-dependent safety changes when harnesses change; it does not test whether Freehand is safe or establish one best harness. Keep the earlier capability experiment's boundary intact. [Local safety-transfer check](../verification/agent-evaluation.md#december-2026-safety-results-do-not-transfer-automatically).
