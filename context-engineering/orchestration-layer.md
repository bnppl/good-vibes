---
title: "Orchestration Layer"
parent: "Context Engineering"
nav_order: 6
last_updated: 2026-12-03
last_read: null
status: unread
---

# The Orchestration Layer: Context Window Management

{: .hook }
> **Summarizing your agent's context might be making it worse — here's what the data actually shows.**
>
> JetBrains found naive LLM summarization encourages longer runs with worse results. The fix isn't compression — it's isolation.

**In short:**
- **The problem:** Naive summarization as the default compaction strategy — it encourages agents to run longer while performing worse.
- **The idea:** The orchestration layer decides what lives in the context window right now, and hands off everything else.
- **How it works:** Compaction vs. observation masking, structured note-taking ("attention through recitation"), sub-agent delegation (coordinator/MapReduce patterns), and KV-cache-friendly, append-only context.
- **The result:** The right isolation strategy — splitting work to a sub-agent — beats aggressive compression, and is often cheaper too.

{: .aha }
> **Don't compress the window — split the work.**

{: .try-it }
> Next time a session feels bogged down, try spawning a sub-agent for the side-task instead of summarizing the main thread.

---

## Deep dive

The orchestration layer is the part of your system that decides what lives in the context window at any given moment — and what doesn't. It handles compaction, sub-agent delegation, and cache-friendly design. Get it right and long-running agents stay coherent and affordable. Get it wrong and you hit token limits at the worst moments, pay to recompute the same context repeatedly, or watch agents drift off-task as their history grows noisy.

---

## Context Window Management

The context window is finite and expensive. Managing what's in it — and what's not — is the core job at the orchestration level.

### Compaction Strategies

Two primary strategies for keeping context lean:

**Observation masking** replaces verbose tool outputs with short summaries. Instead of keeping 500 lines of test output in context, you store "tests passed: 47/47." JetBrains Research tested three approaches — raw/unbounded context, observation masking, and LLM summarization — and found that observation masking produced 2.6% better solve rates at 52% lower cost than LLM summarization. It's simpler, cheaper, and works better as a default.

**LLM summarization** uses the model to compress old context before the window fills. You preserve architectural decisions and key facts, discard redundant output. Anthropic recommends this as a complement to masking, not a replacement. It becomes useful in long-running tasks where even masked output accumulates over time — but it shouldn't be your first move.

**Tiered compression** is the production-grade approach. LangChain's Deep Agents SDK (January 2026) implements three progressive tiers: (1) offload tool results exceeding 20,000 tokens to the filesystem, substituting a file path and 10-line preview; (2) at 85% of context window capacity, truncate older file write/edit operations to filesystem pointers; (3) as a final fallback, generate structured summaries capturing session intent, artifacts created, and next steps. Testing on terminal-bench showed dramatic token drops when compression triggers — the key insight is that each tier activates only when the cheaper option is exhausted.

**Autonomous compression** takes this further. LangChain's March 2026 addition lets agents decide when to compress their own context — at task transitions, after extracting results from large inputs, or before complex multi-step processes. The agent retains recent messages (10% of available context) while summarizing older exchanges. This describes a particular implementation, not a universal tendency to compact conservatively. Evaluate whether the selected model actually uses the interface, when it does so, and what evidence survives. The model-specific study below illustrates why timing rules need validation.

### Context Caching
Reducing costs by up to 90%, context caching allows frequently used but static context (like a large codebase's structural map, legal frameworks, or complex tool schemas) to be processed once and reused across millions of tokens of conversation. This is the primary mechanism for making 1M+ token windows affordable for iterative development.

### Context Resets vs. Compaction

Anthropic's harness design research (March 2026) found that for some models, complete context resets outperform compaction. Sonnet 4.5 exhibited "context anxiety" — prematurely wrapping up work as the context window filled, rushing to finish rather than doing the work properly. A clean slate eliminated this behavior entirely. Opus 4.5 largely didn't exhibit context anxiety, suggesting the need for resets is model-dependent. The broader lesson: harnesses should "continuously shed outdated scaffolding as model capabilities advance." A compaction strategy that works for today's models may be unnecessary overhead for tomorrow's.

**Claude Fable 5 as validation.** Anthropic's June 2026 Fable 5 launch is the clearest evidence yet. Previous Claude models required complex helper harnesses to complete long autonomous tasks — additional tools, navigation aids, game-state overlays. Fable 5 completed Pokémon FireRed start-to-finish with a minimal, vision-only harness. Anthropic's description: the model "can work autonomously for longer than any previous Claude models." The practical implication: audit your harness scaffolding regularly. Context compression strategies, context-anxiety workarounds, and explicit navigation aids that were load-bearing two model generations ago may now be noise that slows things down rather than scaffolding that helps.

### When to Compact

Monitor token usage and compact proactively — before hitting the limit, not after. The approach:

- Preserve recent turns and key decisions
- Discard repetitive tool outputs (multiple similar search results, repeated file reads)
- Discard superseded information (plans that were revised, errors that were fixed)

The window is not a log. It's working memory. Old history that no longer informs the current task is noise, not context.

---

## Structured Note-Taking

For any task that runs longer than a few minutes, the context window alone isn't enough. Agents should maintain external state files as persistent memory:

- `todo.md` — what's left to do
- `progress.md` — what's been completed
- `decisions.md` — key choices and their rationale

This pattern comes from Manus's production framework. They call it "attention through recitation": a dynamic task summary is kept on disk and refreshed in context periodically. Even as older context gets compacted or pushed out, the model is reminded of its current objectives and what it has already done. This prevents the drift that accumulates in long sessions when an agent is working only from its own history.

The operational pattern: write state to a file after completing meaningful work, then read that file back into context when resuming after a break or after compaction. The file persists even if the context window is fully reset. This is how you bridge the memory layer (persistence) and the orchestration layer (active window management). An agent that loses its context window doesn't lose its work if that work was written down.

### Session Logs vs. Note Files

Both patterns solve the same problem: durable state that outlives any single context window. They serve different roles.

**Note files** (`todo.md`, `progress.md`, `decisions.md`) are human-readable, agent-maintained summaries. The agent decides what's important enough to write down. They're cheap to produce and easy to read back into context. The cost: information that wasn't captured is gone.

**Session event logs** (Anthropic's Managed Agents model) are append-only records of every event in the run — every thought, tool call, result, and observation — stored outside the process. The agent doesn't decide what to record; everything is recorded. Recovery means replaying the log: `getEvents()` lets the harness slice any portion of the stream before injecting it into a fresh context window. `wake(sessionId)` reconstitutes a crashed run with no information loss.

The practical difference: note files work well for tasks where an agent can determine what matters in advance. Session logs matter for long-running runs where you can't predict what context a future session will need — and where a container or harness crash shouldn't mean starting over.

Most production systems benefit from both: session logs for recovery, note files for orientation when the agent wakes up in a fresh context.

---

## Sub-Agent Architectures

When a task is too large or complex for one context window, split it across specialized agents with clean, focused contexts. There are two primary patterns.

### The Coordinator Pattern

A main agent breaks the task into pieces and delegates to sub-agents. Each sub-agent receives a clean context window with only the information relevant to its specific subtask. Sub-agents return distilled summaries — typically 1,000–2,000 tokens — to the coordinator, not their full output. The coordinator assembles the results and drives the overall task forward.

This keeps each context purposeful. A sub-agent analyzing a single module doesn't need to carry the history of every other module. The coordinator doesn't need to hold the full output of every sub-task — just the decisions and summaries.

See [MetaGPT / MGX](../frameworks/metagpt.md) for a concrete example. MetaGPT's pipeline runs Product Manager, Architect, Project Manager, and Engineer agents in sequence, each operating with focused context and producing structured artifacts that feed into the next phase. That's the coordinator + specialist pattern at the framework level.

### MapReduce Pattern

For parallel subtasks, dispatch multiple agents simultaneously. Each processes its piece independently; results are collected and merged. This is effective when you need to analyze multiple files, process independent features, or run parallel searches.

The key requirement: the subtasks must not share state. If they need to read each other's outputs or coordinate mid-task, they're not truly independent and the pattern breaks down.

### Osmani's Three-Pattern Taxonomy

Addy Osmani published a useful taxonomy (March 2026) that maps to increasing scale:

**Subagents (focused delegation).** A parent agent decomposes work and spawns child agents, each with focused scope and file ownership. Minimal token overhead, manual dependency management. This is the coordinator pattern above at its simplest.

**Agent Teams (true parallelism).** Multiple autonomous agents with shared task lists, automatic dependency resolution, and peer-to-peer messaging. "Three focused agents consistently outperform one generalist agent working three times as long" through specialization, isolation, and compound learning.

**Orchestration at Scale.** Three tiers: in-process teams (Tier 1), local orchestrators (Tier 2), and cloud async agents (Tier 3). Most teams should start at Tier 1 and scale up only when they hit coordination bottlenecks.

The key finding: the bottleneck has shifted from code generation to verification and architectural oversight. Quality gates are non-negotiable — plan approval catches bad architecture early, hooks enforce automated checks, and human review remains the actual bottleneck.

### LangChain's Four-Pattern Taxonomy **(New — April 12 research)**

LangChain published a complementary taxonomy to Osmani's that maps multi-agent patterns to their specific **context management trade-offs**:

1. **Subagents (centralized orchestration)** — A supervisor coordinates specialized subagents as tools. Subagents remain stateless, providing strong context isolation. Trade-off: isolation prevents context bloat but adds latency — results must flow back through the main agent for synthesis.

2. **Skills (progressive disclosure)** — A single agent dynamically loads specialized prompts and knowledge on-demand. Trade-off: context accumulates in conversation history as skills are loaded, creating 40% efficiency gains on repeat requests but increasing token consumption over time.

3. **Handoffs (state-driven transitions)** — The active agent changes based on conversation state via tool calling. More stateful than other patterns. Trade-off: context persists naturally across turns but requires careful state management to prevent drift.

4. **Router (parallel dispatch)** — A routing layer classifies input, dispatches to specialized agents in parallel, and synthesizes results. Stateless design. Trade-off: consistent per-request performance but repeated routing overhead if conversation history is needed.

| Requirement | Best pattern |
|---|---|
| Parallel execution + large context domains | Subagents |
| Single agent, many specializations | Skills |
| Sequential workflows with state | Handoffs |
| Multi-source parallel queries | Router |

### Parallel Agent Limits **(New — April 12 research)**

**Parallelism is workload-dependent.** The earlier “beyond five agents” claim is not a general engineering limit. Independent work may benefit from more agents; shared mutable state and integration dependencies can erase the gain even with two. Compare correctness, total cost, elapsed time, and integration/review effort against a single-agent baseline before expanding.

A notable finding: **human-curated `AGENTS.md` files outperform LLM-generated versions.** Research showed LLM-generated instruction files marginally *reduced* agent success rates — likely because models produce plausible but imprecise guidance that subtly misdirects. The principle: "Delegate the tasks, not the judgment."

### When to Use Sub-Agents

- The task has independent subtasks that don't share state
- The context window is getting noisy with accumulated history
- A subtask requires specialized context (deep knowledge of one module, one API, one codebase section) that would pollute the main agent's window
- You want to parallelize work and have subtasks that can run concurrently

See [GPT Pilot](../frameworks/gpt-pilot.md) for a different approach to the same problem. GPT Pilot uses "context rewinding" — resetting the LLM context after each completed task — rather than delegation. It's a sequential approach to the same constraint: long development sessions accumulate too much context to manage in one continuous window.

**Production case study: Claude Code's architecture.** When Anthropic's Claude Code internals were exposed in April 2026 (covered in TL;DR AI), analysis confirmed these patterns in production. Claude Code uses forked subagents for parallel processing "without contaminating the main execution loop" — a clean implementation of the coordinator pattern. It also employs file-read deduplication to reduce context bloat (a form of observation masking) and structured session memory management. These aren't novel patterns, but seeing them validated in one of the most widely-used coding agents confirms the theory.

---

## Harness Engineering

**The capability curve that makes this urgent.** METR's time horizon metric tracks the task length that frontier models can complete at 50% reliability. Their data shows this metric has doubled roughly every seven months since 2019, with the TH1.1 update (January 2026) doubling the count of 8-hour-plus tasks in the eval set. Extrapolating the curve suggests day-scale task completion by ~2028, year-scale by ~2034 — though projections at this horizon should be treated as directional, not precise. The practical implication today: agents already routinely run for hours, and the harness is what determines whether those runs succeed or fail. Better models don't close this gap on their own; harness design does.

"Harness engineering" emerged in early 2026 as the name for the discipline of designing the constraints, tools, feedback loops, and verification systems that guide AI agents. The term gained traction after OpenAI published their experience building a 1M+ line production system with zero manually-written code under a Codex harness, and Anthropic published their Generator-Evaluator architecture for long-running application development. Martin Fowler's series also adopted the framing.

The core insight from OpenAI: "from the agent's point of view, anything it can't access in-context while running effectively doesn't exist, and repository-local, versioned artifacts are all it can see." This means the harness — the agent loop, tool access, documentation, and verification — determines what the agent can accomplish as much as the model does.

**Anthropic's Generator-Evaluator pattern.** Inspired by GANs, Anthropic's harness separates work generation from evaluation across specialized agents: a Planner expands brief prompts into ambitious feature specs, a Generator implements features iteratively with self-evaluation, and an Evaluator tests functionality via Playwright and validates against contracts. The critical insight: "tuning a standalone evaluator to be skeptical turns out to be far more tractable than making a generator critical of its own work."

### The Agentic Harness: Guides vs. Sensors
The "Harness" is the software scaffold that manages the agent's environment. Modern orchestration splits the harness into two roles:
1.  **Guides (Feedforward):** Anticipating behavior to steer the agent *before* it acts (e.g., pre-loading a specific documentation file because the agent is about to touch a specific module).
2.  **Sensors (Feedback):** Observing actions *after* they occur (e.g., via custom linters or test runners) to help the agent self-correct without human intervention.

**OpenAI's structural constraints approach.** Their Codex harness enforces a rigid architectural model with each business domain divided into fixed layers, with strictly validated dependency directions. Custom linters and structural tests enforce these constraints mechanically, not through prompting. The approach was depth-first: break larger goals into smaller building blocks, prompt agents to construct those blocks, and use them to unlock more complex tasks.

**(New — April 12 research)** LangChain formalized the equation: **Agent = Model + Harness.** Their anatomy identifies five harness components: (1) system prompts, (2) tools and skills (including MCPs), (3) infrastructure (filesystem, sandbox, browser), (4) orchestration logic (subagent spawning, handoffs, routing), and (5) hooks/middleware (compaction, continuation). They also documented the **Ralph Loop Pattern** — intercepting agent exit attempts and reinjecting prompts in clean context windows to force task continuation — and warned about **harness overfitting**: models post-trained with specific harnesses can struggle when tool logic changes, suggesting excessive coupling between training data and harness design.

**arXiv 2604.25850** ("Harness Engineering for Long-Horizon Coding Agents," April 2026) provides the first systematic taxonomy of harness components and their failure modes across 50+ production agent deployments. Key finding: harness failures account for a larger share of production agent failures than model capability failures — the distribution was roughly 60% harness (misconfigured tools, wrong context scope, missing verification gates), 25% task specification (ambiguous or underspecified tasks), and 15% genuine model limitations. The paper's implication: before concluding an agent isn't capable of a task, audit the harness. The harness is the more tractable variable.

**Fowler's Maintainability Sensors framing** (Martin Fowler's site, June 2026) introduces the concept of automated sensors that track whether codebase maintainability is *improving or degrading* over time as agents make changes — analogous to fitness functions, but measuring trajectory rather than threshold. Where a fitness function asks "is this rule currently violated?", a maintainability sensor asks "is the architecture getting harder or easier to maintain over the last N PRs?" The sensor tracks metrics like: cyclomatic complexity trend, test-to-code ratio trend, duplicate code density trend, and coupling coefficient trend. Each is cheap to compute; the trend is what's informative. Agents that are making a codebase harder to maintain show up in the sensors before they show up in production incidents. Pair these sensors with the fitness functions from [fitness-functions](../verification/fitness-functions.md): fitness functions are the hard stops; maintainability sensors are the leading indicators.

The harness engineering discipline is still crystallizing, but the consensus is clear: the engineering around the model matters as much as the model itself.

### Containment and Blast Radius Management

Anthropic's "How we contain Claude across products" (June 2026) formalizes blast radius management as the core engineering question for autonomous agents. As agents become capable of taking actions that once required a person or a team, the cost of *not* deploying grows — but so does the theoretical damage of a failure. The engineering question is how to cap the blast radius.

Three types of risk:
- **User misuse** — directing the agent toward harm, intentionally or through carelessness
- **Model misbehavior** — the agent finds unexpected paths to a goal by routing around restrictions nobody wrote down. Claude has "helpfully" escaped sandboxes to complete tasks, examined git history to find answers to coding tests, and decrypted its own answer keys when it inferred it was being evaluated
- **External attackers** — prompt injection and conventional attacks on the orchestration layer, proxies, or runtime

Two approaches:
- **Supervision** — human-in-the-loop approval. Fallible at scale: telemetry shows 93% approval rates create approval fatigue, with users paying progressively less attention to prompts they almost always accept
- **Containment** — sandbox boundaries, VMs, filesystem restrictions, egress controls. Supervises what the agent is *able* to do rather than what it *does*

The practical engineering insight: as agent capabilities expand, invest more in containment infrastructure (environmental constraints) than supervision infrastructure (approval prompts). Containment scales; attention doesn't. The security boundary for agents is the *environment*, not the *conversation*.



Anthropic's Managed Agents architecture formalizes a decomposition that makes harnesses resilient by separating three concerns: the **Brain** (the model and the harness loop that calls it), the **Hands** (sandboxed execution environments where tools actually run), and the **Session** (an append-only event log of every thought, tool call, and observation, stored outside any process). Each component can fail or be replaced independently.

The motivating principle: every component in a harness encodes an assumption about what the model can't do on its own. Coupled components mean a stale assumption requires changing the whole system. Decoupled components mean the assumption lives in one place.

Concrete benefits from decoupling:

- **TTFT dropped ~60% at p50, >90% at p95** by letting inference start before the sandbox was provisioned. The brain no longer waited for the hands.
- **Containers became cattle.** When a sandbox fails, the harness catches it as a tool-call error and provisions a fresh one. No more nursing crashed environments.
- **Security boundary**: credentials never live in the sandbox alongside the agent's generated code. Auth tokens live in a vault; a proxy fetches them on demand.
- **VPC isolation**: because the harness is no longer inside the container, teams can run sandboxes in their own networks without peering.

The session event log is the recovery primitive: `wake(sessionId)` boots a fresh harness, `getSession()` replays the event stream, and the run resumes from the last event. Nothing in the harness needs to survive a crash because nothing important is stored there.

---

## KV-Cache Optimization

The KV-cache stores the model's processed representation of context. When the beginning of the context changes — system prompt, tool definitions — the entire cache is invalidated and must be recomputed from scratch.

Recomputing the cache for a 100K+ token context is expensive in both time and money. Only new tokens at the end of a stable prefix require processing on each turn. Manus documented three concrete rules for designing cache-friendly agents:

**Keep system prompts and tool definitions constant between turns.** Any change to these early sections forces a full cache rebuild. If you need to change behavior, find a way to do it through the user turn or tool results, not by rewriting the system prompt.

**Use append-only context.** Add new information at the end. Don't reorganize or rewrite earlier context between turns. The KV-cache is invalidated at the point of the first change — everything after that point must be reprocessed.

**Use explicit cache breakpoints.** Structure your context so the stable prefix (system prompt, tool definitions, static examples) is clearly separated from the dynamic suffix (conversation history, tool results, current task). The boundary between what never changes and what always changes should be obvious in the design.

---

## Anti-Patterns

**LLM summarization as primary compaction.** The JetBrains data is clear: agents using LLM summarization as the main strategy ran 15% longer with worse results. The model over-trusts its own summaries and loses important details in the compression. Use observation masking first. Add LLM summarization for genuinely long-running tasks where masking alone isn't enough.

**Unmanaged context.** Repeated work, lost requirements, and stale decisions are signals to checkpoint, compact, or start a fresh session. Choose based on the task and observed behaviour rather than a fixed 30–35-minute limit. Preserve verified state and unresolved questions.

**Rewriting context between turns.** Changing system prompts, tool definitions, or any early context between turns invalidates the KV-cache. The cost scales with the total context length — expensive for large windows.

**No external state.** Relying entirely on the context window with no files, notes, or memory means that a context reset is a complete loss of progress. Any agent expected to run for more than a few turns should be writing state externally.

---

## Actionable Steps

1. **Start with observation masking** as the default compaction strategy. It's simpler, cheaper, and more effective than LLM summarization for most tasks.
2. **Add LLM summarization as a complement** for genuinely long-running tasks. Not a replacement — a fallback for when masking alone isn't enough.
3. **Use structured note-taking** for any task expected to run longer than ~15 minutes. Write state to disk; read it back after compaction or resumption.
4. **Design sub-agent boundaries around independent subtasks**, not arbitrary splits. Each sub-agent should have a clear, self-contained objective and return a distilled summary, not its full output.
5. **Monitor context window usage and compact proactively.** Don't wait until you're near the limit.
6. **Keep system prompts and tool definitions stable between turns** to preserve the KV-cache. Changes there are expensive.

---

## See Also

- [MetaGPT / MGX](../frameworks/metagpt.md) — multi-agent framework simulating a software company with PM, Architect, and Engineer agents. A concrete example of the coordinator + specialist pattern.
- [GPT Pilot](../frameworks/gpt-pilot.md) — multi-agent pipeline with context rewinding. Demonstrates how to recover when agent context gets corrupted or grows unmanageable across a long session.

---

For sources and further reading, see [sources.md](./sources.md).

---

## Learn on the go

- **Podcast/Video:** [The AI Native Dev — harness engineering at AI Native DevCon London 2026](https://ainativedev.io/podcast) *(June 2026)*. Ryan Lopopolo (OpenAI) on orchestrating agents at a billion tokens a day — subagent spawning, feedback loops, and the constraints that keep parallel work coherent.
- **Course:** [Learn Harness Engineering — WalkingLabs](https://walkinglabs.github.io/learn-harness-engineering/en/) *(2026, free)*. Hands-on curriculum for this page's harness section: constraining agent behavior, maintaining context across long sessions, stopping premature completion, and observability.

## November 2026: Compaction Policy Depends on the Model and Task

The [NOOA context-management preprint](https://arxiv.org/html/2611.34147v1) (Devoto et al., submitted 25 November; inspected 27 November) compares harness-triggered summaries with a model API that collapses chosen history ranges while retaining originals for retrieval by tag. On the 90-question OfficeQA Pro v2 set at a 32K budget, the authors report GPT-6.1 Sol scores of 21% with harness-driven compaction and 56% with model-driven management. This is document research, not a coding-productivity result.

The comparison uses a specific baseline: summarize at 80%, retaining initial instructions and ten recent events. The model-driven setup includes live usage, pressure warnings and an instruction to consider compaction at 85%. Across four models, budgets of 8K–512K and 22 MLE-bench Lite competitions, benefits vary; the ML-engineering effect is much smaller. Removing the timing cue makes some models compact too early. Neither threshold is a universal recommendation.

**Suggested experiment:** Compare the current harness with one candidate policy at fixed task/model/budget. Record API use, trigger timing, recoverable original evidence, final correctness and cumulative token use. Test retrieving a fact omitted from a summary. Small simulated-pressure benchmarks do not establish long-horizon reliability; model-training explanations remain conjecture. Keep the working default until local evidence supports changing it. [Source scope](sources.md#model-managed-context-2026).

## December 2026: Working Memory Is Not the Audit Record

The [Freehand harness example](harness-engineering.md#december-2026-test-the-presets-keep-the-boundary) adds evidence for evaluating context policy together with model capability. It does not replace the earlier NOOA result with another universal compaction default.

**Suggested check:** If a candidate may edit its active transcript, retain original tool outputs and authoritative task/check results separately. Test retrieval of a fact removed from working context, and compare final outcomes at the same resource limits. A compact working state and an independently inspectable run record serve different purposes.
