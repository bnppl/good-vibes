---
title: "Sources"
parent: "Verification"
nav_order: 10
last_updated: '2026-12-17'
last_read: null
status: unread
---

# Sources

An annotated bibliography of key sources on cross-session verification, organized by how essential they are to understanding the field. Cross-session verification is the cluster of practices — fitness functions, contract tests, property-based tests, characterization tests, BDD specs, mutation testing, DDD boundaries — that lets agents make changes today without quietly breaking what other agents shipped yesterday. Sources range from twenty-year-old textbooks to last-month posts.

## Foundational Books

These are the canonical pre-AI references this module rests on. They don't need 2026-specific framing — they're the textbooks. The 2026 reframing happens in the essential reading section; what these books give you is the original vocabulary.

**[Building Evolutionary Architectures](https://www.thoughtworks.com/insights/books/building-evolutionary-architectures-2nd-edition)** (2nd edition)
Neal Ford, Rebecca Parsons, Patrick Kua, Pramod Sadalage

The primary citation for [fitness-functions](fitness-functions.md). Defines fitness functions as automated checks on architectural characteristics — coupling, layer dependencies, performance budgets — that fail the build when a change drifts outside the agreed envelope. The mechanism by which architectural decisions survive contact with subsequent agent sessions. The 2nd edition adds a chapter on automating ADRs that lines up with the 2026 dev.to "Stop Architecture Drift" piece below.

Most useful for: anyone trying to encode architecture as something an agent can fail against, not something a human has to remember.

---

**[Specification by Example](https://gojko.net/books/specification-by-example/)**
Gojko Adzic

The book that took BDD from a testing technique to a collaboration model. Reads in 2026 as a manual for "how to write the artifacts an agent should be programmed against." Adzic's key examples and living documentation map cleanly onto the spec-driven development practices Birgitta Böckeler catalogues a decade later.

Most useful for: BDD as a context-engineering tool, not just a test-writing one.

---

**[Domain-Driven Design](https://www.domainlanguage.com/ddd/)**
Eric Evans

The original. Bounded contexts, ubiquitous language, aggregates, context maps — every primitive used in [ddd-boundaries](ddd-boundaries.md) traces here. The bounded-context idea is the conceptual underpinning for why an `AGENTS.md` per directory works better than a single root file: each context has its own ubiquitous language, and agents need to know which one they're in.

Most useful for: understanding the conceptual foundation before reading anything more recent.

---

**[Implementing Domain-Driven Design](https://kalele.io/books/)**
Vaughn Vernon

The pragmatic companion. Where Evans is conceptual, Vernon is operational. The aggregate-design rules and the chapter on integrating bounded contexts via anti-corruption layers are the most directly useful for agentic codebases — the ACL pattern is the reason agents can work on a modernized service without leaking legacy semantics across the boundary.

Most useful for: shipping DDD in code, not arguing about it on Twitter.

---

**[Working Effectively with Legacy Code](https://www.oreilly.com/library/view/working-effectively-with/0131177052/)**
Michael Feathers

The canonical reference for characterization tests. Pre-dates AI by twenty years; reads in 2026 as if written for the agent-touches-legacy problem. Feathers' definition of legacy code as "code without tests" is exactly the surface area where coding agents fail silently — the failure modes in the Columbia DAPLab paper below are mostly variations on Feathers' seams and sprouts.

Most useful for: anyone whose agent is about to touch a codebase without tests.

---

**[Pact documentation](https://docs.pact.io)**
Pact Foundation

Not a book, but the canonical reference for consumer-driven contracts. The five-minute "What is Pact?" page is the highest-signal short read in the contract-testing space. The model — consumer writes its expectations, broker stores them, provider verifies — is exactly the pattern PactFlow's MCP server (below) exposes to agents in 2026. Worth understanding the human workflow before reading the agent-augmented one.

Most useful for: the underlying mental model before the MCP-flavored 2026 wrappers.

---

## Essential Reading (2025–2026)

The fresh sources that directly shape practice in agentic verification. Each is genuinely worth a careful read.

**[AGENTS.md outperforms skills in our agent evals](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals)**
Vercel, 2026-01-29

Vercel ran head-to-head evals comparing skill-based context injection against a single repository-rooted AGENTS.md and found the flat file won on both quality and cost. The methodology section is the thing — they describe how they actually measured "agent performance" with a reproducible eval harness, which is the exact gap most teams have. Frame alongside the Tessl "your AGENTS.md isn't the problem" piece for the full picture.

Most useful for: anyone deciding how to structure project-level agent context, and anyone who needs a template for measuring it.

---

**[From Prompt Spaghetti to Bounded Contexts: DDD for Agentic Codebases](https://gitnation.com/contents/from-prompt-spaghetti-to-bounded-contexts-ddd-for-agentic-codebases)**
Nikita Golovko (GitNation), 2026

The clearest articulation of the 2026 thesis that DDD is the right organizing principle for agentic codebases. Golovko argues that without bounded contexts, agent context windows fill with conflicting vocabulary and the agent loses the ability to reason about any single subdomain. Treat each bounded context as a unit of agent attention — one AGENTS.md per context, one ubiquitous language, one set of fitness functions.

Most useful for: anyone organizing a monorepo for multi-agent work.

---

**[Property-Based Testing with Claude](https://red.anthropic.com/2026/property-based-testing/)**
Anthropic Red Team, 2026

Anthropic's red team writeup of using Claude to generate property-based tests, find counterexamples, and minimize them. The key finding is that LLMs are much better at proposing properties than example-based tests — the abstract framing of "for all inputs, this invariant holds" lines up well with patterns LLMs are already strong at. Pairs with the arXiv DL4C paper below.

Most useful for: understanding why PBT is the highest-leverage testing style for agent-generated code.

---

**[Agentic Property-Based Testing: Finding Bugs Across the Python Ecosystem](https://arxiv.org/html/2510.09907v1)**
arXiv (NeurIPS 2025 DL4C), 2025-10

The paper that operationalized "point an agent at PyPI packages and have it generate Hypothesis tests." Found real bugs latent for years. The methodological contribution is the loop: agent reads docstring, proposes properties, runs Hypothesis, triages failures, files issues. The closest thing to a reference implementation of agentic PBT in published research.

Most useful for: anyone building an agent loop that generates and runs PBT.

---

**[Introducing the PactFlow MCP Server](https://pactflow.io/blog/pactflow-mcp-server/)**
PactFlow, 2026

PactFlow exposing the contract broker over MCP so agents can read, write, and verify pacts directly. The significance: contract testing was the verification primitive that most resisted agent automation — humans had to coordinate the consumer/provider handoff. MCP collapses that handoff into a tool call. Contracts become a runtime constraint an agent can query, not a process artifact a team has to maintain.

Most useful for: anyone running cross-service work where multiple agents touch both sides of an API.

---

**[Stop Architecture Drift: Operationalizing ADRs with Automated Fitness Functions](https://dev.to/alexandreamadocastro/stop-architecture-drift-operationalizing-adrs-with-automated-fitness-functions-22oi)**
Alexandre Amado Castro (dev.to), 2026

The most concrete worked example of turning ADRs into executable fitness functions in 2026. Castro walks through taking an ADR, encoding it as a custom ArchUnit/dependency-cruiser rule, wiring it into CI, and — critically — referencing it from AGENTS.md so the agent knows the rule exists before it tries to violate it.

Most useful for: turning your ADR backlog into something an agent will actually respect.

---

**[9 Critical Failure Patterns of Coding Agents](https://daplab.cs.columbia.edu/general/2026/01/08/9-critical-failure-patterns-of-coding-agents.html)**
Columbia DAPLab, 2026-01-08

A taxonomy of how coding agents fail in real production use, derived from log analysis: silent regressions, characterization-test gaps, contract drift, "successful completion of the wrong task." Gives you a concrete list of failure modes to design verification for — most techniques in this module map directly onto entries in the taxonomy.

Most useful for: a checklist of what your verification layer needs to catch.

---

**[Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md)**
HumanLayer / Dexter Horthy, 2025-09-23

The "ACE-FCA" essay. Horthy's central argument is that the verification layer is part of context, not separate from it: tests, contracts, fitness functions, and AGENTS.md files are all context the agent uses to constrain its own output. The most-discussed essay in the space (517 HN points). Read after Vercel and Tessl to triangulate.

Most useful for: the unifying argument that ties this whole module together.

---

## Strong References

High-quality material worth knowing about, but secondary to Essential.

**[Beyond Prompt-Only Testing: A Hybrid AI + BDD Approach](https://levi9-serbia.medium.com/beyond-prompt-only-testing-a-hybrid-ai-bdd-approach-with-cucumber-and-playwright-82a98a89946d)**
Levi9 Serbia, 2026

A practitioner writeup of using Cucumber + Playwright as the spec layer an agent is programmed against. Useful because it's specific about which parts of BDD stay human (Gherkin authoring) and which become agent-driven (step impls, page objects, exploratory variants).

Most useful for: a concrete BDD-with-agents pipeline you can copy.

---

**[Introducing touring_test: A Cucumber Extension For Agentic Usability Testing](https://worksonmymachine.ai/p/introducing-touring_test-a-cucumber)**
worksonmymachine.ai, 2026

A Cucumber extension letting an agent execute Gherkin scenarios through a browser and report on usability friction, not just pass/fail. Extends BDD past correctness into qualitative judgment — the agent acts as a synthetic user.

Most useful for: anyone interested in pushing BDD beyond binary assertions.

---

**[Backend Coding Rules for AI Coding Agents: DDD and Hexagonal Architecture](https://medium.com/@bardia.khosravi/backend-coding-rules-for-ai-coding-agents-ddd-and-hexagonal-architecture-ecafe91c753f)**
Bardia Khosravi, 2026

A concrete AGENTS.md-style document encoding hexagonal-architecture invariants. Entries are tight ("domain layer must not import from infrastructure", "use cases return result types") and the format is directly liftable.

Most useful for: a starting template for your own architecture-rules file.

---

**[Bridging Development Gaps with AI-Augmented Contract Testing (Part 3)](https://pactflow.io/blog/ai-automation-part-3/)**
PactFlow

The third in PactFlow's series on AI + contracts, focused on how agents can author contracts from OpenAPI specs and verify them across teams. Lighter than the MCP server post, but useful for the workflow framing.

Most useful for: the team-process side of agent-authored contracts.

---

**[PactFlow Drift: Spec-driven API testing](https://pactflow.io/blog/schemas-can-be-contracts/)**
PactFlow, 2026-03-24

PactFlow's "Drift" feature, which treats schemas as enforceable contracts and detects drift between spec and implementation. Agents that change handler code without updating schemas trigger an immediate failure rather than a silent regression caught weeks later.

Most useful for: catching agent-induced schema/handler drift at PR time.

---

**[Making REST APIs Agent-Ready: From OpenAPI to Model Context Protocol Servers](https://arxiv.org/html/2507.16044v1)**
arXiv, 2025-07

Tooling for auto-generating MCP servers from OpenAPI specs. The generated MCP surface is itself a contract — agents interacting via MCP can't drift from the spec without the MCP layer rejecting the call.

Most useful for: anyone building the MCP layer between agents and existing services.

---

**[Use Property-Based Testing to Bridge LLM Code Generation and Validation](https://arxiv.org/abs/2506.18315)**
arXiv, 2025-06

Argues PBT is uniquely well-suited as a validation layer for LLM-generated code, because the semantic gap between "natural-language spec" and "property" is smaller than between "spec" and "example test." Conceptual lead-up to the NeurIPS DL4C paper above.

Most useful for: the theoretical case for PBT-first validation of agent output.

---

**[Mutation Testing with AI Agents When Stryker Doesn't Work](https://alexop.dev/posts/mutation-testing-ai-agents-vitest-browser-mode/)**
Alex Op, 2026

Using an agent for mutation-style perturbations when Stryker can't be wired in (browser-mode Vitest). Offloads mutation generation to the agent itself rather than a dedicated mutator.

Most useful for: anyone whose stack doesn't have a working mutation-testing tool.

---

**[The Pitfalls of Test Coverage: Introducing Mutation Testing with Stryker and Cosmic Ray](https://prodsens.live/2026/02/01/the-pitfalls-of-test-coverage-introducing-mutation-testing-with-stryker-and-cosmic-ray/)**
prodsens.live, 2026-02

A clean introduction with two specific tools (Stryker for JS/TS, Cosmic Ray for Python). The central argument — coverage measures which lines ran, mutation testing measures whether the tests would notice if those lines were wrong — is the foundation for [test-the-tests](test-the-tests.md).

Most useful for: anyone new to mutation testing as a concept.

---

**[Fitness Functions: Automating Your Architecture Decisions](https://lukasniessen.medium.com/fitness-functions-automating-your-architecture-decisions-08b2fe4e5f34)**
Lukas Niessen, 2026-02

A more accessible companion to the Ford/Parsons book. Catalogues categories of fitness functions (coupling, security, performance, resiliency) with concrete tooling for each. A "what could I actually measure" prompt list.

Most useful for: brainstorming which fitness functions your project actually needs.

---

**[AI Architecture Drift: How AI Agents Erode Your Codebase](https://techdebt.best/ai-architecture-drift/)**
techdebt.best, 2026

A practitioner essay on the failure mode this module is designed to prevent: agents making locally-correct changes that aggregate into architecture-level drift. Mitigation list is conventional (fitness functions, ADRs, code review) but the framing is sharp.

Most useful for: convincing a skeptical team that architecture drift is the actual risk.

---

**[Your AGENTS.md file isn't the problem. Your lack of evals is](https://tessl.io/blog/your-agentsmd-file-isnt-the-problem-your-lack-of-evals-is/)**
Tessl, 2026-02-25

The counter-argument to AGENTS.md tuning: stop fiddling with the prompt and start measuring outcomes. Walks through a minimal eval harness for project-specific agent behavior. Read alongside Vercel for both sides.

Most useful for: the methodological frame for evaluating any verification practice.

---

**[agents-md-evals (GitHub repo)](https://github.com/vltansky/agents-md-evals)**
vltansky, 2026

An open-source eval harness specifically for AGENTS.md variations. Useful as a starting point if you want to actually measure whether your project context file helps or hurts.

Most useful for: a working code starting point for AGENTS.md evals.

---

**[Legacy Code Modernization Using AI: Safe Steps, Tools, and Pitfalls](https://www.codegeeks.solutions/blog/legacy-code-modernization-using-ai)**
CodeGeeks, 2025–2026

Safe-steps approach to agent-led legacy modernization: characterization tests, ACLs, incremental strangler. Conventional but well-organized.

Most useful for: a checklist for kicking off a legacy-modernization project with agents.

---

**[You May Need an Anti-Corruption Layer](https://jessewarden.com/2025/09/you-may-need-an-anti-corruption-layer.html)**
Jesse Warden, 2025-09

A blog-length explainer of the ACL pattern from DDD with examples. The ACL is the structural pattern that makes incremental agent-led modernization safe — without it, legacy semantics leak into new code and the agent's locally-correct changes accumulate into systemic mess.

Most useful for: understanding why ACLs are the load-bearing pattern for legacy work.

---

**[Spec-driven development: Unpacking one of 2025's key new AI-assisted engineering practices](https://www.thoughtworks.com/en-us/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices)**
Birgitta Böckeler (Thoughtworks), 2025

Böckeler's catalogue of what "spec-driven development" actually means in 2025 practice: living specs, BDD as context, machine-checkable acceptance criteria. The most balanced overview in the space.

Most useful for: situating this entire module within the broader 2025 SDD conversation.

---

**[How to Build the Anti-Corruption Layer Pattern](https://oneuptime.com/blog/post/2026-01-30-anti-corruption-layer-pattern/view)**
OneUptime, 2026-01-30

A working refresher on ACLs with concrete code examples in TypeScript. Pairs well with the Warden post: where Warden argues *when* you need an ACL, OneUptime shows *what one looks like* once you've decided.

Most useful for: a fast practical reference when you're standing up a new ACL and want a structural template.

---

**[Architecture Fitness Function — Encyclopedia of Agentic Coding Patterns](https://aipatternbook.com/architecture-fitness-function)**
aipatternbook.com, 2026

A short catalog entry that frames fitness functions specifically as the mechanism for "agents bouncing off rules" — the cleanest one-page articulation of the agent angle on the technique. Useful as the link to send a colleague who hasn't read Ford yet.

Most useful for: a quick pointer when introducing the concept to teammates new to fitness functions.

---

## May 2026 Updates

**[DataPRM: Process Reward Modeling for Silent Error Detection](https://arxiv.org/abs/2504.20015)**
arXiv (2025–2026)

A dataset and training methodology for teaching agents to detect "plausible-looking but wrong" outputs — the silent error pattern that dominates the Columbia DAPLab failure taxonomy above. DataPRM pairs agent outputs with human-labeled correctness signals at each *intermediate reasoning step*, not just final answers, enabling process reward models (PRMs) that assess step-level correctness. Agents fine-tuned on DataPRM are better at catching reasoning errors in their own chain-of-thought before they propagate to confidently-incorrect outputs. The key insight: fluency and correctness are decorrelated — the most dangerous agent outputs are wrong answers that sound exactly right. PRMs interrupt the fluency-without-accuracy failure mode.

Most useful for: anyone building agents that need to self-verify, or evaluating whether agent output trustworthiness can be improved beyond instruction-tuning alone.

---

**Observability as evaluation.** An emerging pattern (discussed at Agentic Conf Hamburg 2026 and in multiple practitioner posts): treating **production traces as continuous eval signals**, not just debugging artifacts. Rather than running offline evals periodically, teams instrument their agent pipelines to emit structured trace events — tool calls, context snapshots, output quality scores — and run anomaly detection on those streams. When a regression appears (a drop in task completion rate, an uptick in retry loops, a shift in tool usage patterns), the observability layer catches it before it accumulates into a significant quality degradation. The Claude Code postmortem above is the canonical negative case: the regression ran undetected for a month because the team lacked continuous outcome-level monitoring. Observability-as-evaluation closes that gap by making "is my agent getting worse?" a continuously answered question, not a periodic audit.

Most useful for: teams running agents in production who want regression detection faster than weekly eval runs.

---

## April 2026 Updates

The last ~30 days have been dense — the AGENTS.md eval debate flared, two new property-based testing tools (Bombadil, Hegel) hit the front page within a week of each other, and a postmortem of a month-long Claude Code regression made the rounds. Highlights:

**[Lessons from the Claude Code Postmortem: Why AI Agents Fail Silently](https://earezki.com/ai-news/2026-04-23-claude-code-felt-off-for-a-month-here-is-what-broke/)**
earezki.com, 2026-04-23

A reflective post on the Claude Code "felt off for a month" incident, focused on the silent-failure pattern: agents continued producing plausible-looking output while a regression eroded quality across the user base. The takeaway: you need outcome-level evals running continuously, not just unit-level tests.

Most useful for: the case study for "why prod evals aren't optional."

---

**[Hegel: a universal property-based testing protocol](https://hegel.dev)**
Hegel, 2026-04-09 (133 HN points)

A protocol-level PBT proposal portable across languages and runners. Today's PBT tools are language-siloed (Hypothesis, fast-check, QuickCheck) and an agent working across a polyglot codebase has to context-switch between idioms. Hegel's protocol is meant to collapse that.

Most useful for: anyone running agents across a polyglot codebase.

---

**[PactFlow Drift](https://pactflow.io/blog/schemas-can-be-contracts/)**
PactFlow, 2026-03-24

Cross-referenced from Strong References above — included here because the late-March release sits inside the recent-sweep window and was discussed alongside the April PBT releases.

Most useful for: spec-vs-implementation drift detection.

---

**[Bombadil: Property-based testing for web UIs](https://github.com/antithesishq/bombadil)**
Antithesis, 2026-03-19 (257 HN points)

Antithesis's PBT tool aimed specifically at web UIs — the surface area where PBT has historically been weakest. The HN thread is worth reading for the skepticism (browsers are nondeterministic, properties on UIs are hard to write) and Antithesis's responses.

Most useful for: closing the PBT gap on the frontend.

---

**[Cq — Stack Overflow for AI coding agents](https://blog.mozilla.ai/cq-stack-overflow-for-agents/)**
Mozilla.ai, 2026-03-23 (225 HN points)

A queryable knowledge base aimed at agents, with verified answer snippets and provenance. Indirect verification angle: if agents can pull from a curated, versioned source instead of regurgitating training-set patterns, the surface area for confidently-wrong answers shrinks.

Most useful for: thinking about external knowledge sources as a verification surface.

---

## HN Threads

High-signal community discussions. Where the HN item URL wasn't captured during the research sweep, the article URL is used with a note.

**[AGENTS.md outperforms skills in our agent evals](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals)** — 524 points (via HN discussion). The thread surfaces every major skeptical position on AGENTS.md and Vercel's responses; the most useful single thread for understanding how practitioners think about project-context files.

**[Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md)** — 517 points (via HN discussion). The largest thread in the context-engineering conversation. The disagreements in the comments are often more valuable than the post itself.

**[Bombadil: Property-based testing for web UIs](https://github.com/antithesishq/bombadil)** — 257 points (via HN discussion). Skepticism about PBT on nondeterministic surfaces, plus Antithesis engineers replying in-thread.

**[Cq — Stack Overflow for AI coding agents](https://blog.mozilla.ai/cq-stack-overflow-for-agents/)** — 225 points (via HN discussion). Strong debate on whether agent-targeted knowledge bases are a real category or repackaged search.

**[Hegel: a universal property-based testing protocol](https://hegel.dev)** — 133 points (via HN discussion). Smaller thread but high signal on the polyglot-PBT question.

## October 26, 2026: Evaluation and Containment

- [Demystifying evals for AI agents — Anthropic](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (January 9, 2026). Defines tasks, trials, traces, outcomes, and grader choices; practical recommendations rather than a controlled universal comparison. Used in [agent evaluation](agent-evaluation.md).
- [How we contain Claude across products — Anthropic](https://www.anthropic.com/research/how-we-contain-claude) (May 25, 2026). Primary engineering account of containment and its implementation failures. Used in [agent security](agent-security.md).
- [How AI assistance impacts the formation of coding skills — Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills) (January 29, 2026). Small randomized study of mostly junior developers learning an unfamiliar library; immediate assessment, not longitudinal retention evidence.
- [Effective harnesses for long-running agents — Anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) (November 26, 2025). Incremental progress, durable handoffs, and verification across context windows; does not establish a universal session-duration cutoff.

**Evidence rule:** Numerical claims need their original source and scope. Distinguish source findings from heuristics and suggested exercises. The five-task starter, four-week schedule, self-explanation prompts, and lab protocols in this plan are proposed learning activities, not validated universal thresholds.

## October 26, 2026: Study Research Catch-up

- [Expo: Your skills need an evaluation mechanism](https://expo.dev/blog/your-skills-need-an-evaluation-mechanism) (2026-10-08). Practitioner experiment; specific plugin, tasks, model configuration, and repeated runs.
- [LongHarness v1](https://arxiv.org/abs/2610.13075v1) (2026-10-09). Preprint; document-reasoning evaluation, not coding productivity.
- [Context Privilege Escalation v2](https://arxiv.org/abs/2609.01222v2) (2026-09-02). Preprint; results concern the harness versions examined.
- [Anthropic: Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/research/infrastructure-noise) (2026-02-05). Older coverage gap; environment confounder in Terminal-Bench 2.0.

See the [research run record](../study-briefings/2026-10-26.md) for scope, application, and remaining gaps.

<a id="agentbouncer-2026"></a>

## November 25, 2026: Runtime Effect Mediation

**[AgentBouncer: Defending Software Engineering Agents via Dynamic System-Call Mediation](https://arxiv.org/html/2611.30621v1)** — Pascal Joos and Michael Pradel, CISPA; arXiv v1, submitted 23 November 2026, inspected 25 November. Read threat model, implementation, evaluation configuration/results and limitations. Research findings reported by authors; no independent execution or company-adoption claim.

The study contrasts pre-effect mediation with tool-trajectory checks and post-event termination. Its 340 attacks combine 85 adapted RedCode goals with four vectors; the benign control has 85 SWE-bench Verified instances. Default agent/arbiter: GPT-5.6 Luna, medium effort, mini-swe-agent, $2/40-cycle limits. Baselines include translated/adapted policies, so results are configuration-specific. Kernel/tools/provider are trusted; code/data publication is future work in v1. Residual attacks, semantic visibility, arbiter injection, stale/promoted cache decisions, benchmark contamination and single-agent generalisability limit conclusions. Supports the [security chapter's effect check](agent-security.md#november-2026-deny-the-effect-before-it-happens) and Week 3 card 11, not a production-security ranking.

<a id="modernization-evidence-2026"></a>

## November 26, 2026: Modernization and Oracle Provenance

[How to choose the next safe step in application modernization](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/) — Sam Quakenbush, published 25 November 2026, inspected 26 November. Read the evidence inventory, feasibility fork, PiggyMetrics/DOOM qualifications and skill/policy boundary. First-person public application experiments and advice; not internal GitHub-wide practice, controlled comparative productivity evidence or independently reproduced runs.

The [doc-and-modernize skill at 1899b18](https://github.com/github/awesome-copilot/blob/1899b18da3fa5183652f86165917d553cba1850a/skills/doc-and-modernize/SKILL.md) was inspected for mode selection, feasibility, testability and CI milestones. Artifact publication date was not independently established; inspection date is not its release date. The article's safety levels are a heuristic, not a standard. Its DOOM checks use modernized-engine outputs, while the ADempiere example reports a selected business write checked against a legacy result; neither proves all workflows or production deployment. The skill's human-only administration assumption is not adopted as a universal claim about platform APIs. No installation, migration or public-demo execution was performed.

<a id="rust-parity-2026"></a>

## November 27, 2026: A Moving Production Oracle

[Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust), Anthropic Engineering, published 25 November; inspected 27 November. Read verification, privacy, inner/outer and memory loops. First-party retrospective; no implementation revision, independent reproduction or causal productivity estimate established. Supports the [scoped migration case](characterization-and-handoff.md#november-2026-matching-outputs-still-needs-review).

<a id="gitlab-sandbox-probe-2026"></a>

## December 2, 2026: Sandbox Activation Evidence

[How to verify your GitLab Duo Agent Platform sandbox rules](https://about.gitlab.com/blog/verify-duo-agent-platform-sandbox-rules/) — Ricardo Amarilla Villalba, published 30 November; inspected 2 December. Reported practice: flexible/strict probes on 16 October and flexible rerun on 17 November. Read configuration, setup boundary, checks and limitations. No probe execution or revision-pinned installation review. Supports the [containment example](agent-security.md#december-2026-verify-the-sandbox-started).

<a id="review-ensembles-2026"></a>

## December 2, 2026: Review Ensemble Evidence

[More agents, fewer blind spots: Inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) — Alejandro Carderera de Diego and Timothée Defoin, published 30 November; inspected 2 December. Read aggregation and measurement methods. Reported experiments: 1.4 million PRs, 16 September–7 October; 30,000 internal GitHub/Microsoft reviews, 2–7 October. Related-company samples are not independent replications. Supports [coordination](../agent-patterns/multi-agent.md#december-2026-agreement-can-hide-a-miss) and [evaluation](agent-evaluation.md#december-2026-review-recall-needs-a-reference-set); no company-wide practice claim.

<a id="session-target-identity-2026"></a>

## December 4, 2026: Bind Checks to the Intended Session

[Harness Engineering. Part 4: Many sessions, one human](https://blog.cloud-eng.nl/2026/12/03/harness-engineering-part-4-many-sessions-one-human/) — Anton Sizikov, published 3 December; inspected 4 December through indexed original text. Read isolation, ports/shared state, integration and disclosure. Direct page retrieval failed. The author discloses GitHub employment and personal opinions. This is guidance, with no verified practice period or measured improvement established here. Supports the [target-identity check](agent-evaluation.md#december-2026-a-green-check-needs-the-right-target), not company-profile claims. No configuration commands or runtime were independently verified.

## December 8, 2026: Security Review Needs Evaluated Intent

<a id="security-review-context-2026"></a>

### Clover: security-review context and business-logic flaws

- **Sources:** [Meitar Ronen's authored article](https://clover.security/blog/do-frontier-models-improve-ai-security-code-review/), published **6 December 2026**, and [Ronen/Cohen research report](https://go.clover.security/hubfs/PDF%20assets/Frontier%20models%20raise%20cost%2C%20context%20raises%20recall%20-%20AI%20security%20code%20review%20of%20business-logic%20flaws.pdf). The PDF's independent publication/revision date is not established. Inspected **8 December**: article, report methods, results, worked case and limitations. No experiment was reproduced.
- **Protocol:** 27 main diffs from Plane, Grafana and Kubernetes; 68 of 81 planted flaws were implemented and therefore scored. These are generated study targets, not evidence of those organisations' internal practices. Compare repository/diff only, specification, and specification plus feature threats/countermeasures. The threat review saw the specification, not the code or withheld answer key; answer-key conditions are separate controls.
- **Configuration:** Claude Mythos 5.1, Opus 5.5 and Sonnet 5.5 in Claude Code; GPT-6 Astra, GPT-6.1 Sol and GPT-6 Luna in Codex. Eight review skills/prompts were distributed across the two harnesses; the study's frontier releases predate its mid-tier releases. Exact installed harness revisions were not independently verified. Pooling tiers is not a universal model ranking.
- **Scoring:** Recall within the first ten findings, with partial catches included, using Opus 5.5 as judge. A second judge regraded 108 mid-tier no-context reviews, with reported 91% agreement; this calibration excludes context conditions. Precision is explicitly unmeasured. Reviewer token costs exclude judging and do not price the whole secure-development process.
- **Finding:** Feature-specific threat-review context improved aggregate detection; the specification alone did not. The worked Plane case shows a filter dismissing a genuine finding as consistent with the PRD. That selected case illustrates a failure mechanism, not its prevalence.
- **Limits:** Vendor-authored study, small generated sample, planted business-logic flaws, one configuration set and model-based grading. Small differences may be noise. No result establishes production incident reduction, all-class vulnerability detection, independent replication or safe automatic merging. Monetary extrapolations and a best-model recommendation are not adopted here.
- **Used in:** [Agent evaluation](agent-evaluation.md#december-2026-a-specification-is-not-a-security-verdict), main Card 12 and the locally adapted review-packet bootstrap recipe.

<a id="harness-safety-transfer-2026"></a>

## December 12, 2026: Safety Results Need a Harness Boundary

[More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety, v1](https://arxiv.org/html/2612.09954v1) — Achu Menon, Rishi Jha, Ning Yang and David Lindner; submitted **6 December 2026**, inspected **12 December**. Read methods, results, limitations and Appendix A's versions, limits and scoring. Experiment dates are not established. Author-reported preprint evidence; no independent reproduction or installation.

Four models (Gemini 3.1 Pro Preview, GPT 5.6 Sol, Claude Opus 5, GLM 5.2) are compared across OpenCode, OpenHands, Cline, evaluation-specific references and model-matched vendor CLIs where tested. Five settings cover misalignment, misuse, tool poisoning, constraint violations and cyber capability; coverage varies. Harness orderings and prompt/tool effects change with model and task. This is not a safest-harness ranking or an internal company development case.

Appendix A.2 pins OpenCode 1.17.13; OpenHands CLI 1.16.0 / SDK 1.21.0; Cline CLI 3.0.46 / SDK 0.0.65; Gemini CLI 0.49.0; Codex 0.145.0; Claude Code 2.1.220. These are study versions, not installation recommendations. Some outcomes use model judges, others deterministic checks. Valid refusals and budget-exhausted attempts remain in denominators; unusable technical runs are replaced. Limits do not match token budgets. Provider filtering, restricted scenarios and Gemini-selected CyberGym tasks limit generalisation. Different outcome scales must not be combined into one safety score. Multi-agent and compaction mechanisms remain untested.

Supports the [evaluation lesson](agent-evaluation.md#december-2026-safety-results-do-not-transfer-automatically) and its clearly labelled local adaptation. Finding no difference on a small fixture does not prove robustness.

<a id="process-adherence-2026"></a>

## December 14, 2026: Patch Correctness and Process Adherence

[Coding Agents (Don’t) Adhere to Process Requirements, v1](https://arxiv.org/html/2612.12229v1) — Zipeng Ling and coauthors; submitted **8 December 2026**, inspected **14 December**. Read extraction, mutation methods, scoring, experimental setup, results and limitations. Experiment dates and exact installed harness revision were not independently established; no reproduction ran.

The preprint extracts 771 rules from 51 instruction sources. Its adherence experiment evaluates **14 mandatory rules**, four models and 100 sampled SWE-bench Pro tasks in mini-SWE-agent, not all 771 rules across production hosts. Original/deleted/reversed/inserted instructions are separate conditions. Passing and failing patch-test groups did not show a statistically significant adherence difference under the reported tests; this does not establish statistical independence or universal failure rates.

A model judges trajectory/rule pairs; a rule that never triggers also receives a positive score. Human validation covers 110 sampled trajectories against one author's labels, with roughly 90% agreement. Annotation development and evaluation share manually labelled material; single-annotator bias remains. These limits rule out treating the headline score as an unconditional compliance rate.

This is author-reported preprint evidence, not demonstrated company-wide practice at the authors' employers or an enforced security boundary. Supports [separate process checks](agent-evaluation.md#december-2026-a-correct-patch-does-not-prove-the-process) and our local instruction/bootstrap adaptation. Do not copy destructive reversed rules into real work.

<a id="uber-task-oracle-2026"></a>

## December 17, 2026: Validate the Evaluation Task

[Uber SWE Benchmark](https://www.uber.com/us/en/blog/uber-swe-benchmark/), Uday Kiran Medisetty and coauthors; published **16 December**, inspected **17 December**. Full primary body read directly; web-page retrieval failed. [Company S06](../companies/uber/sources.md#s06) records population, oracle, score construction and limits. No private implementation or experiment was independently verified.

Supports the [task-oracle lesson](agent-evaluation.md#december-2026-validate-the-task-oracle-and-the-score-mix), Card 02 and our bootstrap adaptation. Measured and projected scores, model-judged quality and machine gates, and task cost versus delivery cost remain distinct. It supplies no universal model recommendation.
