---
title: "Characterization & Handoff"
parent: "Verification"
nav_order: 9
last_updated: 2026-12-06
last_read: null
status: unread
---

# Characterization & Handoff

{: .hook }
> **The verification artifacts from this entire module are useless if the next session doesn't discover them. Build the safety net — then make sure the next session runs it.**
>
> You can have the most rigorous verification surface in the world; if the next session doesn't see it, the agent cheerfully bypasses all of it.

**In short:**
- **The problem:** Without an answer to the handoff question, every other technique in Module 4 is decorative — the next session starts cold and reinvents reality from whatever files it happens to read first.
- **The idea:** Where the legacy component can run, characterization tests capture its behavior before migration; otherwise name the testability gap; the handoff problem is solved by co-location + instruction-layer pointers + CI as backstop.
- **How it works:** Characterize → pin behavior in tests → human reviews tests against intent → agent modifies code with the net in place; AGENTS.md names commands, directories, thresholds, and high-risk areas; HANDOVER.md protocol for mid-task transitions.
- **The result:** An 8KB AGENTS.md verification surface produced 100% pass rate vs. 79% for equivalent information packaged as skills (Vercel eval, Jan 2026).

{: .aha }
> **Discovery is uncertain. Enforced checks are a backstop.** Make checks easy to find locally, configure the required branch checks, and verify that failures block merging.

{: .try-it }
> Add a "Verification surface" section to your AGENTS.md: name the exact commands to run, the directories holding artifacts, the numeric thresholds (mutation floor, coverage floor), and the high-risk areas where snapshot updates require explanation. One paragraph, four bullets, zero ambiguity.

---

## Deep dive

Two problems share this session because they are the same problem. **Characterization tests** pin behavior in legacy code before an agent is allowed to touch it — they answer the question "what does this actually do, before I let something rewrite it?" The **handoff problem** asks the harder follow-up: where do those tests, the scenarios from [bdd-for-agents](bdd-for-agents.md), the contracts from [contract-testing](contract-testing.md), and the fitness functions from [fitness-functions](fitness-functions.md) live so that the *next* agent session — fresh context, no memory of yours — discovers them?

Without an answer to the handoff question, every other technique in Module 4 is decorative. You can build the most rigorous mutation-tested, contract-verified, architecturally-fenced verification surface in the world; if the next session doesn't see it, the agent reinvents reality from whatever subset of files it happens to read first. So this session closes Module 4 by tying the artifacts to the discovery mechanism that makes them load-bearing.

## Characterization Tests for Legacy

The canonical reference is still **Michael Feathers, *Working Effectively with Legacy Code*** (2004). Twenty-two years later, nothing has displaced it. Feathers's central move: before changing legacy code, **characterize its current behavior with tests** — not the tests you wish the code passed, but the tests that capture what the code *currently does*, including the bugs. Once you have that net, you can change the code and the tests will scream when behavior shifts. Without the net, you're flying blind and calling it refactoring.

The agent equivalent inverts the model's natural tendency. Drop an agent into legacy code and its first instinct is to "improve" — rename a confusing variable, extract a function, simplify a condition. Each of those edits silently re-specifies behavior. The discipline is to make the agent's **first task in any legacy area "write tests until you can describe what this code does."** Only then does it modify. This is uncomfortable for the agent (and the human watching) because it feels slow. It is slow. It is also the only way to know that the modification preserved what mattered. The "test the tests" rigor from [test-the-tests](test-the-tests.md) applies here too: a characterization test that doesn't fail when you mutate the legacy code is characterizing nothing.

## Approval / Golden / Snapshot Tests

The modern lightweight form of characterization is **approval testing** — sometimes called golden-master or snapshot testing. The tools are mature: **ApprovalTests** (Llewellyn Falco's library, ports across most languages), **jest snapshots** in JS, **insta** in Rust, **syrupy** in Python. The mechanism is identical across all of them: serialize the system's output, store it as a "golden" file, and on every test run compare current output to the stored version. Any drift fails the test.

Approval tests shine when the output is complex enough that hand-writing assertions is tedious or fragile: **rendered HTML, generated code, formatted JSON responses, template output, log streams**. You don't have to articulate "the output should contain these 47 specific values"; you let the system show you and lock that down.

The trap is the one-keystroke approval. When a snapshot test fails, the tool offers to update the golden file. Pressing the button without reading the diff converts characterization into theatre — the test now characterizes whatever the code currently does, which is what it always does, which is nothing. The discipline: **review the diff every time a snapshot updates, with the same care as a code review, just lower ceremony**. For agents this means the snapshot-update step requires a human-readable explanation of why the output changed, not just `--update-snapshots`.

## The Pattern: Characterize, Then Modify

Concretely, the workflow with an agent looks like this:

1. **Agent**: "Read this module and describe its behavior in plain English. Include edge cases, error paths, and anything that looks unintentional."
2. **Agent**: "Write tests that pin every behavior you described, even ones you think are buggy. Mark the suspicious ones with a comment, but lock them in."
3. **Human**: review the *tests* for correctness against intent. Not the code — the tests. Does this set of tests actually describe the contract this code is fulfilling for the rest of the system?
4. **Agent**: now modify the code, re-running tests after each change. Any failing test triggers a stop-and-explain: was this an intentional behavior change, or a regression?

The split mirrors the **outside-in BDD pattern from [bdd-for-agents](bdd-for-agents.md)**: human reviews the spec (here: the characterization test), agent writes the implementation. The cognitive load on the human is concentrated where it matters — on the *intent* expressed in tests — and the mechanical work of hitting the intent is the agent's. Capture a legacy oracle before migration where feasible. If the old component cannot run until it is changed, use the bounded testability path below rather than claiming nonexistent baseline evidence.

This is also where the Module 3 habits from [agentic-tdd](agentic-tdd.md) and [comprehension-debt](comprehension-debt.md) meet legacy code. TDD on a greenfield is a discipline; TDD on legacy is a survival mechanism. The characterization tests *are* the missing comprehension layer — they translate "what this code does" from the implicit folklore of whoever wrote it into executable specification.

## November 2026: When the Legacy Baseline Cannot Run

Sam Quakenbush's [25 November modernization account](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/) distinguishes a broken application from a broken test dependency. His PiggyMetrics probe found some tests working while embedded-database setup blocked others; the next step was repairing that test dependency, not redesigning the system. These are reported public experiments, not GitHub-wide internal practice or our reproduced runs.

**Suggested decision fork:** Time-box a feasibility check. If the old component can run at an acceptable cost, capture agreed external behaviour before migration. If it cannot run without changes, document the blocker, restore testability through one small reversible slice, and state which comparisons remain unavailable. Record when a usable baseline and an enforced CI gate first become possible; a workflow file alone does not make its check required.

An oracle's origin matters. The article's DOOM snapshots came from the modernized engine: they protect later behaviour but do not independently establish parity with a period-correct legacy binary. Label new-only snapshots accordingly; seek approved legacy outputs or domain-reviewed expectations where available. The [pinned skill](https://github.com/github/awesome-copilot/blob/1899b18da3fa5183652f86165917d553cba1850a/skills/doc-and-modernize/SKILL.md) packages a procedure, not your production policy or a universal safety standard. [Source scope](sources.md#modernization-evidence-2026).

## November 2026: Matching Outputs Still Needs Review

Anthropic's [25 November Rust migration report](https://www.anthropic.com/research/migrating-api-to-rust) describes replaying one model response through both API implementations, avoiding stochastic reply differences and duplicate billing. Agents reproduced mismatch fingerprints locally; reviewed fixes then faced production shadow checks.

A local match was insufficient: an engineer rejected a hard-coded service response that passed the verifier. **Suggested check:** audit ported assertions and review whether the fix preserves the intended dependency, then validate beyond synthetic fixtures. This is a self-reported production migration, not a controlled productivity study or a claim that parity proves correctness. [Evidence scope](sources.md#rust-parity-2026).

## December 2026: a handoff is a dated snapshot

Pocock's [5 December handoff artifact](https://github.com/mattpocock/skills/blob/4536c43243015826ff5a107fa6379f3f2419ae6c/skills/productivity/handoff/SKILL.md) now asks for a timestamp and a fresh check of changing branches, PRs and issues. This is a **published instruction**, inspected 6 December, not evidence of successful execution. Its manual-only invocation, temporary destination and source references are detailed in [S16](../engineers/matt-pocock/sources.md#s16).

**Our adaptation:** put the observed revision, check result and observation time beside each important conclusion. At resume, inspect current state before retrying a pending operation. Label assumptions; a timestamp alone does not validate them. Keep durable tests and decisions in their established project locations. If a portable note lives in temporary storage, deliberately preserve it and its referenced files when crossing an environment or session boundary.

## The Handoff Problem

Here's the part the literature still under-treats. You finish a session having built a beautiful verification surface — characterization tests for the billing module, Pact contracts for the auth API, an architecture fitness rule preventing domain code from importing infrastructure, a BDD scenario suite for the new checkout flow. You close the laptop. Tomorrow, a different session of the same agent (or a different agent entirely) opens, gets a task in the same area, and reads… whatever files it happens to discover first.

If those verification artifacts are not discovered, the next session **cheerfully bypasses them all**. It does not run your fitness functions because it does not know they exist. It edits legacy/billing without running the golden tests because nothing told it golden tests live there. It writes a feature that violates a contract it never read.

The verification artifacts are useless if the next session doesn't discover them. There are three discoverability layers, used together:

1. **Co-location.** Tests next to the code they cover. Scenarios next to the features they describe. Contracts in a known top-level directory. The agent's file-discovery heuristics weight proximity heavily: if it opens `legacy/billing/charge.ts`, it is overwhelmingly likely to also notice `legacy/billing/__tests__/`. It is overwhelmingly *unlikely* to notice `tests/integration/legacy/billing/charge.spec.ts` six directories away. Put the verification near the thing being verified.
2. **Instruction-layer pointers.** `AGENTS.md` / `CLAUDE.md` names the verification surface explicitly: which commands to run, which directories hold which artifacts, what thresholds matter. This is the [instruction-layer](../context-engineering/instruction-layer.md) doing exactly the job it was designed for: telling a fresh session what the project considers true. The orchestration layer ([orchestration-layer](../context-engineering/orchestration-layer.md)) is what makes sure the instruction file actually loads in the first prompt; co-location is what makes the artifacts findable once the agent goes looking. They are complementary, not redundant — see [agentic-dev](../context-engineering/agentic-dev.md) for the broader pattern.
3. **CI as backstop.** CI can block a merge when the relevant check is required by the effective branch policy. Verify both that the workflow runs and that a failed check prevents merging; a workflow file alone is not enforcement. Instruction pointers help local discovery, while the required gate supplies an independent backstop.

The empirical evidence on instruction files matters here. The **Vercel "AGENTS.md outperforms skills in our agent evals"** post (Jan 2026, 524 HN points) ran a controlled eval on Next.js 16 API tasks: an 8KB AGENTS.md file produced a **100% pass rate**, versus **79%** for the equivalent information packaged as skills. The handoff file is not optional, and its format matters. AGENTS.md is currently the format that wins.

The **[vltansky agents-md-evals](https://github.com/vltansky/agents-md-evals)** findings sharpen the picture further: in controlled testing, 25 of 26 assertions passed identically with and without a 755-line instruction file. Most AGENTS.md files are 80–95% redundant because of the **codebase-teaches-patterns effect** — well-structured codebases make most instruction rules redundant. The model reads `package.json`, scans existing components, follows import patterns, and matches conventions automatically. Realistic improvement deltas from AGENTS.md are +3–10% for well-structured projects; the gains come almost entirely from the rules the codebase *cannot* teach: coupling decisions, workflow requirements, decision-making preferences, and domain context that isn't visible in any single file.

The **Augment Code benchmark evaluation** (from their system prompt analysis comparing identical models across tools) adds a sharper frame: identical tasks on identical models scored 17 problems apart depending on context engineering quality — a gap equivalent in magnitude to a model generation upgrade. Their framing: "a good AGENTS.md is a model upgrade." The mechanism is the same as the Vercel eval: right information at the right time lets the model skip re-deriving known constraints and spend that capacity on the actual work. **[Sebastian Raschka (rasbt)](https://x.com/rasbt)** provides the useful counterpoint: in his testing, the majority of rules in typical AGENTS.md files are things capable models would already do without instruction. The rules that carry genuine information — cross-session constraints, domain-specific decisions, things the model cannot infer from the codebase — are often a small fraction of the total file. The practical synthesis: the "model upgrade" framing applies, but *only* to the rules with genuine information content. The rest trains the agent to skim. Trim to the rules that would cause a real failure if missing.

## AGENTS.md / CLAUDE.md Patterns for Verification Handoff

Here is what a verification-aware AGENTS.md section looks like in practice. Tight, concrete, copyable:

```markdown
## Verification surface

Before declaring any task done:
1. Run `npm run test` (unit + scenarios in `features/`).
2. Run `npm run fitness` (architecture rules; see `architecture/rules.ts`).
3. Run `npm run contracts` (Pact provider verification).
4. If you touched `legacy/billing/`, characterization tests in `legacy/billing/__tests__/golden/` MUST pass — do not update snapshots without explaining the diff.

Mutation score floor: 70% on `domain/`, 80% on `payments/`. Run weekly via `npm run mutation`.
```

Read what this block is doing. It **names the commands** the agent should run, so there's no guessing at script names. It **names the artifact directories** so the agent knows where to look when something fails. It **calls out the high-risk area** (`legacy/billing/`) by name and attaches a non-negotiable rule (snapshots don't update without an explanation). It **sets numeric thresholds** for mutation score, so "good enough" has a definition rather than a vibe. And it tells the agent which checks are per-task versus per-week, so the cost-benefit is legible.

What it does *not* do is explain why each rule exists, lecture about software engineering, or dump the project's history. The **Tessl "Your AGENTS.md file isn't the problem. Your lack of evals is"** piece (Feb 2026) makes the case bluntly: the file is only as good as the eval loop validating it. Without measurement, it accretes — every incident adds a paragraph, nothing ever gets removed, and within six months the file is a 40KB folklore document the agent skims and ignores. The fix is to **treat AGENTS.md as a tested artifact**: A/B test rules, keep the ones that change behavior, delete the ones that don't.

The **vltansky agents-md-evals** tool operationalizes this with a "Keep Test" for each rule: a rule survives if it passes at least one criterion: **Specificity** (it says something precise, not generic), **Behavior change** (it actually changes what the agent does), **Surprise** (the agent would do the wrong thing without it), **Pain** (removing it has caused incidents), **Frequency** (it applies to something the agent does regularly), or **No feedback loop** (it covers a constraint the build or tests can't enforce). If a rule fails all six criteria *and* shows no discrimination in A/B tests, it is dead weight. Delete it. The **vltansky agents-md-evals** repo on GitHub is the concrete tool for this — it runs comparative evals on AGENTS.md variants and reports which rules actually move the pass rate. Their headline finding from early adopters: most files are **80–95% redundant**, and trimming improves agent behavior rather than degrading it.

**The `@import` pattern.** Modern AGENTS.md and CLAUDE.md files support an `@<filename>` directive that pulls in referenced files inline — for example, `@verification/rules.md` loads that file's content as if it were written directly. For verification handoff this enables hierarchical instruction organization: a root `AGENTS.md` imports `verification/AGENTS.md` (mutation floors, test commands) and `contracts/AGENTS.md` (broker URL, provider verification commands) without loading all of it into every context. The agent sees the import directive in the root file and follows it when entering that directory. This is the [progressive-disclosure](../context-engineering/instruction-layer.md) principle applied to instruction files themselves — discovery tokens are cheap, full content loads only when relevant. It also solves an accrual problem: when each domain area owns its verification rules in a co-located file, the rules stay close to what they govern and get updated by whoever is working in that area, rather than accumulating in an omnibus root file that nobody owns.

For a broader survey of the file hierarchy and how CLAUDE.md, AGENTS.md, and per-skill files compose, see the **Data Science Collective "Complete Guide to CLAUDE.md and AGENTS.md 2026"**. For the specific pattern of emitting a `HANDOVER.md` at session end so the next session can pick up mid-task, see the **Ilyas Ibrahim Mohamed "4-Step Protocol That Fixes Claude Code's Context Amnesia"** piece — it codifies a handover prompt template worth stealing wholesale. The four steps: (1) summarize the end goal and why it matters, (2) document the approach being taken and why alternatives were ruled out, (3) list steps completed and their outcomes (including failed attempts — these are the most valuable), and (4) describe the current failure or open question the next session should start from. A HANDOVER.md built from these four elements gives the incoming session correct information about trajectory, not just state. Dexter Horthy's ACE-FCA writeup arrives at the same structure through a different route — their compaction prompt outputs the same four elements: goal, approach, steps done, current failure. The format is converging because it matches what agents actually need to avoid re-doing work and re-learning constraints that were already discovered.

For a more ambitious direction, **Mozilla.ai's Cq** ("Stack Overflow for AI coding agents," March 2026, 225 HN points) is an early shot at cross-session knowledge sharing as *infrastructure* rather than per-repo convention — a queryable knowledge base with verified answer snippets and provenance, meant to give agents a curated source to pull from rather than regurgitating training-set patterns. If agents can pull verified, versioned answers from Cq instead of synthesizing from training data, the surface area for confidently-wrong outputs shrinks. None of these have replaced AGENTS.md, but the space is moving.

## Closing the Loop Back to Module 1

This module took the verification habits from Module 3 — the per-session loop of [agentic-tdd](agentic-tdd.md) and [comprehension-debt](comprehension-debt.md) — and extended them into **artifacts that span sessions**. Cross-session regression suites ([cross-session-regression](cross-session-regression.md)). Behavior scenarios in shared `features/` directories. Domain boundaries that survive because [ddd-boundaries](ddd-boundaries.md) are encoded in [fitness-functions](fitness-functions.md). Contracts that don't drift because [contract-testing](contract-testing.md) catches the drift. Tests whose own value is checked by [test-the-tests](test-the-tests.md).

But the artifacts only work because the **instruction layer** and **orchestration layer** point the next session at them. Module 1 was about making the next session see the right things; Module 4 is about making the build refuse to proceed when those things are violated. **Verification and context engineering are two halves of the same problem.** Context engineering without verification is well-organized hope. Verification without context engineering is well-engineered checks that the agent never runs. Module 4 sits on top of Module 1; neither is sufficient alone.

## Action Step

Identify a legacy file in your codebase that you'd be afraid to let an agent touch. (You know the one. Everyone has one.) In a single session, generate characterization tests with the agent following steps 1–3 from "The Pattern" above — describe behavior, write tests pinning each behavior, you review the tests against intent.

Then open a *fresh* session. Give the agent only the tests and your `AGENTS.md`, and ask it to refactor the file. Watch what happens. Note where the verification net catches the second session's misunderstandings — wrong assumption about an edge case, accidental behavior change in an error path, snapshot drift it tries to silently approve. **Each gap is a fitness function, contract, or scenario you should add.** Each catch is evidence that the handoff worked.

The exercise produces two artifacts: a hardened legacy module, and a calibrated sense of how much your verification surface actually carries across the session boundary. Most teams discover both numbers were lower than they assumed.

## Learn on the go

- **Podcast:** [Craft 2026 — Legacy code in the AI era with Michael Feathers](https://www.avkpodcast.hu/p/craft-2026-legacy-code-michael-feathers) *(June 2026)*. The author of the canonical characterization-testing book on the current question: is AI generating legacy code faster than ever, and what does "characterize before you touch" mean when the toucher is an agent?
- **Course:** [The Complete Claude Code & Claude Cowork Masterclass](https://www.udemy.com/course/claude-aiagents-cowork-masterclass/) — Udemy *(2026, live course — new lessons added as Anthropic ships features)*. The most current hands-on coverage of the handoff surface this page describes: CLAUDE.md, skills, and session workflows.
- **Podcast/Video:** [The AI Native Dev](https://ainativedev.io/podcast) *(ongoing, 2026)* — the podcast most consistently covering AGENTS.md, skills, and cross-session knowledge patterns as they evolve; the AI Native DevCon London 2026 episodes are the current state of the handoff conversation.

---

**Next Session:** [sources](sources.md)
