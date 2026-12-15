---
title: "Memory Layer"
parent: "Context Engineering"
nav_order: 5
last_updated: '2026-12-15'
last_read: null
status: unread
---

# The Memory Layer: Short-Term, Long-Term, and Episodic Memory Systems

{: .hook }
> **Your agent's memory isn't a record of the past — it's a claim, and claims go stale.**
>
> Treat memory as authoritative and you'll eventually act on something that used to be true.

**In short:**
- **The problem:** Agents either drown in accumulated noise (unbounded history) or repeatedly forget what they learned (no persistence).
- **The idea:** Three distinct memory types — short-term (conversation), long-term (cross-session), and episodic (what happened, not just what's true) — each need different handling.
- **How it works:** Belief-update patterns (update facts rather than accumulate them), file-based memory systems (MEMORY.md), and deliberate pruning.
- **The result:** Memory is only useful when it's treated as fallible — verified against current reality, not trusted blindly.

{: .aha }
> **Memory is a hypothesis about the present, written in the past** — verify before trusting.

{: .try-it }
> Open one memory or notes file your agent relies on. Check whether its claims are still true right now.

---

## Deep dive

Memory in context engineering means deciding what information persists across turns and sessions, what gets retrieved and when, and what gets discarded. Get this wrong and your agent either drowns in accumulated noise or repeatedly forgets what it learned. This document covers the three distinct memory types, how to retrieve from them effectively, and the anti-patterns that undermine each.

## Short-Term Memory — Conversation History

The default context: previous turns in the conversation. Short-term memory is what lets the model reference earlier decisions, correct a misunderstanding from three messages ago, and maintain coherent multi-step workflows without being re-briefed at every turn.

It works well for referencing earlier requirements, building on prior discussion, and keeping the model oriented within a single task. The problem is that it degrades over time.

Long sessions can accumulate stale decisions, superseded plans, and noisy tool output. There is no verified universal 35-minute cutoff or duration-to-failure multiplier in the primary sources checked for this revision. Monitor repeated work, missed requirements, and context pressure; checkpoint at coherent task boundaries and preserve verified state. See Anthropic’s [long-running agent guidance](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) for incremental work and durable handoffs.

This is the core tension in short-term memory: you need history for continuity, but history degrades performance over time. You can't simply dump everything into context and expect performance to hold. This tension drives most of the strategies in the orchestration layer — context compression, turn summarization, and explicit pruning of resolved threads.

## Long-Term Memory — Cross-Session Persistence

Long-term memory is information that survives beyond a single conversation. Two fundamental approaches:

**Structured memory with belief-updates** (recommended for most cases): store facts as structured fields with clear keys, and update them in place when new information arrives rather than appending. A record like `user_role: "senior backend engineer"` gets overwritten when the user's role changes. No contradiction accumulates, no search is needed to find the current value, and the memory stays clean over time. This is harder to implement than append-only, but it pays off as memory grows.

**Unstructured memory** — append-only logs — is simpler to implement but degrades as the log grows. Contradictions accumulate. Retrieval becomes noisier. You end up needing search and summarization on top just to make it usable, which adds complexity you would have avoided with structured memory from the start.

**File-based memory** sits between the two and is worth calling out specifically. Claude Code's MEMORY.md pattern is a practical implementation: an index file pointing to categorized memory files on disk — user preferences, feedback on past work, project context, external references. The filesystem is the memory store; the index file is always loaded into context. This scales reasonably well for agent workflows where memory categories are known in advance and don't require fuzzy retrieval.

The key design decision: what is worth persisting versus what is derivable from other sources? Memory should store what is NOT available elsewhere. User preferences, feedback, project context, past decisions — these aren't in any file you can read. Code structure, function signatures, git history — these are better derived fresh from source. Storing derivable information wastes memory space and creates staleness risk without adding anything that a tool call wouldn't give you more reliably.

**Memory synthesis evidence.** The earlier unsourced “ChatGPT Dreaming V3” paragraph and its “first major product” claim are withdrawn. See the dated November study below for inspectable evidence; no product-first or industry-adoption ranking is established here.

## Episodic Memory — Learning from Experience

Episodic memory is different from factual memory. It's not "the API uses REST" — it's "last time we tried approach X, it failed because Y." It's the record of what happened, not just what's currently true.

This kind of memory is underused and underappreciated in agent design. Manus's insight is instructive here: deliberately preserve error traces in context rather than cleaning them up. If you remove all evidence that an approach was tried and failed, the model has no reason not to try it again. The error trace is the negative example. Keeping the wrong stuff in is a feature, not a bug.

Episodic memory is useful for avoiding repeated mistakes, learning from past debugging sessions, remembering which approaches the user preferred or rejected, and building a history of what worked and what didn't in a given codebase or workflow. An agent that can say "we tried parallelizing this step last week and it caused race conditions" is more useful than one that treats every session as the first.

The challenge is that episodic memories are inherently larger and noisier than factual memories. A fact is a key-value pair. An episode is a sequence of events with context. Retrieval needs to be more aggressive about filtering — you want the relevant past attempt, not every session in the log.

**Self-improving agents.** An emerging pattern (covered in TL;DR Dev, January 2026) extends episodic memory into a feedback loop: agents can improve through environmental modification rather than static weight adjustments. By recording what worked and what didn't, then modifying their own instruction files or tool configurations based on those episodes, agents turn episodic memory into a self-improvement mechanism. This goes beyond passive recall — the memory actively changes future behavior.

## Memory Retrieval

Having memory is useless if you retrieve the wrong piece at the wrong time. Four retrieval strategies, each suited to different memory types:

**Keyword and tag matching** works well for structured memory with clear categories and keys. If you know what you're looking for, exact matching is fast and reliable.

**Semantic search** handles unstructured memory where the query might not match exact terms. Useful when the episodic record uses different vocabulary than the current question.

**Recency-weighted retrieval** reflects a basic truth: recent memories are usually more relevant. Weight by recency alongside relevance score, especially for episodic memory where the most recent attempt is typically most informative.

**Always-loaded versus on-demand** is a design decision, not a retrieval strategy. Some memory belongs in context unconditionally — user preferences, project goals, active constraints. Other memory (past debugging sessions, prior feature work) should only enter context when relevant to the current task. Deciding which category each memory type falls into is part of schema design, not something to resolve at retrieval time.

The staleness problem applies to all of it: memory is a claim about the past, not the present. "The API uses REST" was true when you recorded it. It may not be now. Before acting on a remembered fact, verify it against the current state. Treat memory as a starting point for investigation, not a substitute for it.

**Placement beats recency.** Agent Loom's research (May 2026) challenged the assumption that recency is the primary driver of attention within a context window. Their finding: *where* critical information appears often matters as much as *when* it was added. Content placed at the end of a long context window received higher attention weight than the same content buried in the middle, regardless of relative recency. The effect was most pronounced in contexts with heavy middle-section noise — the model effectively downweighted middle content and paid proportionally more attention to beginnings (system prompt) and endings (most recent turns).

The practical implication for memory retrieval: **ranking by recency decides which memories to retrieve; injection position decides which retrieved memories get attention.** Critical instructions or facts injected from long-term memory should land either early (system prompt, if they're always-relevant) or late (immediately before the current turn, if they're situational) — not dropped into the middle of an already-populated context. This also explains why the always-loaded versus on-demand split is an architectural decision, not just a token-budgeting one: the always-loaded context (system prompt) gets privileged attention because of *where it sits*, not just because of *what it contains*.

## Continual Learning: The Three-Layer Framework **(New — April 12 research)**

LangChain published a framework (early 2026) that reframes memory as part of a broader continual learning system. Rather than thinking about memory in isolation, they identify three layers where agents can improve over time:

1. **Model layer** — updating weights through fine-tuning or reinforcement learning. The main risk is catastrophic forgetting: models degrade on previously learned tasks when trained on new ones. Expensive, slow, but high ceiling.

2. **Harness layer** — optimizing the code, tools, and instructions that power the agent. Systems can analyze execution logs and use coding agents to suggest harness improvements (as demonstrated by "Meta-Harness" research). This is where context engineering improvements live — better prompts, better tool schemas, better compaction strategies.

3. **Context layer** — updating external configuration (instructions, skills, memory files) that customizes the harness without changing its core code. Updates can happen offline (analyzing past traces) or in real-time as the agent works. This is what Claude Code's MEMORY.md and self-improving agents are already doing.

The enabling infrastructure is **traces** — the full execution path of what an agent did. Traces power improvement at all three layers without requiring architectural changes.

The practical insight: most teams focus exclusively on the model layer (waiting for better models) or the context layer (tweaking prompts). The harness layer — systematically analyzing execution logs to improve tooling and orchestration — is underutilized and immediately actionable. Different scaling levels apply: agent-level memory, user-level personalization, and organization-wide improvements can all operate simultaneously.

---

## Anti-Patterns

**Unbounded history**: never trimming conversation context, letting noise accumulate turn by turn until the model is reasoning over a wall of irrelevant prior exchanges. The failure mode is gradual — performance degrades slowly, not catastrophically, which makes it easy to miss.

**Never pruning memory**: storing everything forever makes retrieval noisy and increases the chance of acting on stale information. Memory requires maintenance. What goes in should eventually come out or get updated.

**Treating memory as authoritative**: acting on remembered facts without checking whether they're still true. This is the most dangerous anti-pattern because it's invisible — the model reasons confidently from a premise that stopped being accurate last month.

**Storing derivable information**: filling memory with code patterns, file structures, or git history that should be read fresh from source. This adds staleness risk, consumes memory space, and provides no benefit over a tool call that reads the current state directly.

## Actionable Steps

1. **Design a memory schema before implementing.** What categories of information do you persist? What is the update strategy — overwrite or append? What triggers pruning? These decisions are much harder to change after the system is running than to get right upfront.

2. **Default to structured memory with belief-updates over append-only logs.** It requires more upfront thought, but it stays clean over time and avoids the retrieval complexity that append-only logs eventually demand.

3. **Build verification into memory retrieval.** The pattern should be: "memory says X — let me check whether X is still true." This is especially critical for facts about external systems, APIs, team structure, and anything that changes independently of your agent.

4. **Separate what to remember from what to look up.** User preferences, feedback, project context, and past decisions belong in memory. Code structure, function signatures, and git history belong in tools. Mixing them degrades both.

5. **Establish the always-loaded versus on-demand split explicitly.** Universal context — user role, project goals, active constraints — loads every session. Situational context — past debugging sessions, prior feature work — retrieves only when relevant. Don't leave this implicit or you'll end up front-loading everything by default.

---

## Learn on the go

- **Read (short):** [How AI Agents Actually Remember: Inside Mem0, Supermemory, and Letta](https://kenhuangus.substack.com/p/how-ai-agents-actually-remember-inside) — Ken Huang *(2026)*. Mechanism-level comparison of the leading memory frameworks — how each one decides what to write, retrieve, and forget.
- **Read (short):** [Agent Memory at Scale 2026: Letta, Zep, Mem0, and LangMem Compared](https://agentmarketcap.ai/blog/2026/04/10/agent-memory-vendor-landscape-2026-letta-zep-mem0-langmem) *(April 10, 2026)*. The current vendor landscape for this page's persistence patterns, with the trade-offs (bolt-on memory layer vs. memory-native runtime) mapped out.

## October 2026: Separate Evidence from Conclusions

[LongHarness](https://arxiv.org/abs/2610.13075v1) (October 9 preprint) manages evidence and conclusions explicitly rather than leaving both in an expanding transcript. Its evaluation concerns document reasoning with GLM-5.3-Flash and Qwen3.8-Flash on OfficeQA Pro, AA-LCR, and LongBench v2; it does not establish coding-productivity gains.

**Proposed coding exercise:** Extend a handoff with a small evidence ledger: claim, source path and revision, check performed, current status, and unresolved question. Mark superseded claims when code changes. Ask a fresh session to verify one conclusion from its source. This adapts the research idea; it is not a reproduction of the paper's system.

## November 2026: Consolidation Needs an Oracle

Anthropic's [6 November memory study](https://www.anthropic.com/research/components-of-agent-memory) separates transcripts, notes, richer representations and injected context. Its CL-Bench 1.0 database task starts fresh sessions with persistent memory files; stronger models recorded validated rules, while weaker ones retained untested guesses. The Pokémon comparison uses one run per model and is not a coding-productivity study.

**Suggested adaptation:** Label each durable rule as tested or provisional, attach its evidence, and recheck it after relevant code changes. Evaluate consolidation against fresh-session task outcomes rather than note volume. Background rewriting can preserve a mistake as easily as a useful lesson.

## Shared knowledge updates

For a proposed separation between reporting a gap and changing reusable guidance, see [report gaps before promoting shared knowledge](knowledge-layer.md#november-2026-report-gaps-before-promoting-shared-knowledge). Keep the proposed change's source and scope visible; this coding exercise is an adaptation, not a demonstrated personal workflow.

## December 2026: Learn from Closed Work Too

Coinbase's [Pain2PR case](../companies/coinbase/research.md#december-pain2pr-is-a-separate-feedback-loop) reports source-linked lessons from merged and closed PRs, retrieved by product/code area. This is context curation, not model retraining; human direction and current evidence remain authoritative. The account does not establish a causal productivity benefit.

**Our adaptation:** preserve what was decided, why, supporting sources, applicability and unresolved questions. A rejected approach can prevent repetition without becoming a permanent prohibition. Recheck relevance before reuse; memory complements independently reviewed regression checks.
