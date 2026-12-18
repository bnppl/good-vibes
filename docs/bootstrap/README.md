# Project bootstrap wizard

Route: `/pipeline/bootstrap/`. A browser-only four-step wizard over `assets/pipeline-catalog.json`: brief → curate → working rules → Markdown export. It does not execute setup, call a model, create accounts or send project briefs to a server.

## Evidence and setup treatment

The catalogue retains its source relationships, dates, practice scope and qualifications. Search supports tool/process names and engineer/company evidence; filters narrow stage, entity and setup availability. The optional five-item foundation is an editorial starting set, not a best-stack ranking or an assertion that a source uses all five together.

`assets/bootstrap-recipes.json` adds a reviewed setup treatment to all current catalogue entries:

- **Public tool:** verify official current documentation, compatibility and prerequisites before installing in the requested scope.
- **Published artifact:** inspect source, host support and licence; adapt only the chosen capability. Pinned research revisions and installed versions are separate records.
- **Local process:** create a small project-owned procedure/check, explicitly labelled as our adaptation.
- **Internal-system pattern:** adapt the documented process locally; do not fabricate installation of private Minions, Fleetshift, River, Agent Chip, Toolshed or similar systems.
- **Setup research required:** investigate a supported public path, otherwise mark blocked/deferred. A named tool in an account is not an installation recipe.

Regenerate recipes after reviewing catalogue changes:

```sh
python3 docs/bootstrap/build_recipes.py
python3 docs/pipeline/validate_catalog.py
node --check assets/js/bootstrap-prompt.js
node --check assets/js/bootstrap-wizard.js
```

The generator has a reviewed availability map and targeted operational instructions; other entries have scoped, source-guided adaptation/research instructions. It intentionally does not embed guessed installation commands or claim current package versions. Newly indexed entries without recipes fall back visibly to setup research.

## Prompt generation

`bootstrap-prompt.js` generates a standalone prompt with project brief, stack/environment, selected timing/isolation/CI/retry/review decisions, item-specific instructions, all selected attributions and source qualifications, an execution plan, completion evidence and a selection manifest. The agent is asked to create actual configuration, verify one minimal local slice and write `docs/bootstrap.md` with exact versions/commands/results and deferred work. Repository instructions are inspected before writing; existing work is preserved. Unselected infrastructure and deployment are outside bootstrap scope.

The project rules are the user’s adaptations. A factory’s prescribed failing-test-first work is not recast as tests-after. Selected explicit test-first practices conflict with tests-after selection or a tests-after global rule. Exports are disabled until required brief/selection fields and those conflicts are resolved. Existing migration tests are distinguished from a universal TDD claim. Selecting no CI provider defers provider-dependent work instead of pretending that CI ran. Browser tools on a non-web project produce a fit note. Internal/unknown setup paths remain visible in both UI and prompt.

`bootstrap-wizard.js` handles catalogue fetch, filtering, selection, pagination, keyboard-accessible navigation, browser-local draft persistence and Blob/clipboard export. Text is rendered with DOM text nodes; project prose is fenced with a dynamically sized Markdown fence. The downloaded filename is `bootstrap-prompt.md`, UTF-8, real line breaks. Export always regenerates from current state; changing selections while reviewing also updates the preview. If storage or clipboard is unavailable, download remains usable. Reset affects only the wizard’s own draft key.

## Validation

Earlier browser checks covered required inputs, preset selection, catalogue/entity search, empty results, evidence expansion, mixed verification conflicts and their resolution, internal-system adaptation text, exact downloaded Markdown bytes/filename, state restoration, live preview after removing a selection, all four steps at 320/390/768/1440 pixels, dark mode and reduced motion. Local catalogue validation checks 40 profiles, 190 entries and 259 source associations. The GitHub Pages Jekyll build is the full deployment check.

## Expanded AI skill support

The reviewed skill inventory adds 51 individually inspected public SKILL.md files across Addy Osmani, Matt Pocock and Agent Scripts, bringing the catalogue at that expansion to 181 entries (68 typed as skills/commands; 53 with exact-file installation metadata including two existing entries). Each source is pinned and linked from an engineer skill-inventory page. Published artifacts are not relabelled as personal adoption. Swift helper upstream credit and per-folder licence requirements are retained.

The wizard provides an entry-type selector, a published-skills shortcut, source-folder/invocation information, required companion selections and an installation-host choice. The prompt groups selected skills by repository, includes exact files and research revisions, preserves manual-only invocation, checks companion assets and root references, and requires actual host discovery verification. Missing required companions block export and can be added explicitly in one action; nothing is silently installed or added. Addy's per-skill shared-reference portability gap and Agent Scripts' maintainer-machine assumptions are called out. A skill workflow's external side effects are not executed as installation smoke tests.

## 18 November evidence additions

Two appended catalogue IDs preserve previous selections: `platform-16` (external sandbox prototypes) and `learn-8` (PostHog CI signal-driven repair). Recipes distinguish public prototype inspection from an internal-system adaptation and require path-specific checks. The [12 November GitHub guide](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/) reinforces separate project configuration and per-host discovery/tools/permission checks; it does not establish GitHub-wide internal use.

## 19 November evidence additions

`context-glossary-adrs` indexes a reported personal feature account; `verify-threat-pack-hunts` indexes a separate security-team case. Their setup steps are local adaptations, with no guessed installation of an internal platform. Existing pinned skill versions and IDs remain unchanged.

## 20 November: proportionate specs and enforced access

The existing acceptance and shared-instructions recipes (`define-3`, `context-3`) now ask for a spec owner/review trigger where relevant and distinguish tool discovery from enforced invocation policy. These are proposed local setup checks, not additional claims about the profiles attributed to those catalogue items. Catalogue IDs, evidence dates and pinned skill revisions are unchanged. See the [guide sources](../../context-engineering/sources.md#november-20-2026-specification-and-tool-policy-evidence).

## 22 November: knowledge-change proposals

The existing glossary/ADR and repository-instruction recipes (`context-glossary-adrs`, `context-6`) now include a source-linked queue for proposed shared-guidance changes. They are our coding adaptations of the [knowledge-curation discussion](../../context-engineering/knowledge-layer.md#november-2026-report-gaps-before-promoting-shared-knowledge), not new evidence about the existing attributed profiles. No skill revision, catalogue identity or install command changed.


## 23 November: evaluate team fit

The existing `plan-1` recipe now requests a bounded team comparison and coordination-failure records when parallelism is justified. This is our adaptation of the [coordination evidence](../../agent-patterns/multi-agent.md#november-2026-a-solo-winner-may-be-a-poor-teammate); it adds no tool installation, skill revision or new attribution to an existing profile. Catalogue IDs and source dates remain unchanged.

## 24 November: skill evaluation and retirement

The existing outcome-measurement recipe (`learn-3`) now requests a matched no-skill baseline, pinned run configuration and an explicit keep/shorten/retire decision after upgrades. This is our adaptation of [Uber’s November skill account](../../companies/uber/sources.md#s04), not a public installation of Skill Workshop. Existing skill IDs, installation revisions and saved selections are preserved. The pipeline and comparison views consume the refreshed C12 claim.

## 25 November: check effects, not only alerts

The existing `platform-16` recipe now asks for unchanged disposable markers and continued benign operation when testing a boundary. This is our adaptation of the [AgentBouncer preprint](../../verification/sources.md#agentbouncer-2026), not a change to the attributed sandbox project's evidence or pinned revision. A denial log or killed process alone does not establish that a prohibited effect was prevented. No research implementation or new skill is installed.

The existing `ship-1` CI-repair recipe also distinguishes push, approval and merge authority and asks for effective required-check/policy-mode inspection. This follows the [Claude Ship capability note](../../agent-patterns/production.md#november-2026-pr-repair-approval-and-merge-are-different-powers); it does not add that service to the selected tools or configure remote branch rules.

## 26 November: feasible baselines and pending tasks

The existing `verify-9` migration recipe now distinguishes runnable legacy baselines from a blocked component needing a small testability slice. It requires oracle provenance and separates new-only snapshots from legacy parity. This is our adaptation of [Quakenbush's reported experiments](../../verification/sources.md#modernization-evidence-2026), not a claim about every source profile associated with the recipe or a new skill installation.

The existing `context-8` handoff recipe records pending remote task IDs/server identity and requires state inspection before replaying work. It follows [documented MCP task semantics](../../context-engineering/sources.md#mcp-extensions-2026); cancellation acknowledgement is not rollback. Catalogue IDs, pinned skill revisions and unselected integrations remain unchanged.

## 27 November: verify compaction before changing defaults

The existing `context-8` handoff recipe now retains pointers to original evidence and requests a fixed-task/model/budget comparison before changing compaction timing. This is our adaptation of the [NOOA study](../../context-engineering/sources.md#model-managed-context-2026), not a new assertion about the profiles attributed to that recipe. No NOOA installation, model selection, pinned skill revision or catalogue ID changes.

The `verify-9` recipe adds assertion/dependency review, following the [migration case](../../verification/characterization-and-handoff.md#november-2026-matching-outputs-still-needs-review); source-profile attributions are unchanged.

## 29 November: retain partial results without declaring success

The existing `context-8` handoff recipe adds [stream completion state](../../agent-patterns/production.md#november-2026-partial-output-is-not-completion). This local adaptation changes no source-profile attribution or installation choice.

## 30 November: CircleCI factory pattern

`platform-circleci-chunk` adds the [reported factory case](../../companies/circleci/research.md) as a local process adaptation. Access remains waitlisted/unverified; no installation command is generated. Existing selections, IDs and pinned skills remain unchanged.

## 6 December: dated portable handoffs

`skill-matt-handoff` adds one separately pinned published artifact, bringing the supplemental inventory to 52 files. Its 5 December revision was inspected on 6 December. The original 51 pins and inspection dates are preserved through a per-item `checked` override with the original inventory date as fallback. The recipe preserves manual invocation, temporary-storage limits, source references and host checks; no installation command or effectiveness claim is inferred. Comparison claims and personal-use dates remain separate. See [S16](../../engineers/matt-pocock/sources.md#s16).

## 7 December: diagnose before tuning

The existing `learn-3` outcome-measurement recipe now asks for a trace-based bottleneck hypothesis, one-variable check and separate queue/rate-limit timing. This is our adaptation of [swyx's diagnostic essay](../../context-engineering/sources.md#ai-systems-bounds-2026), not a new practice attribution to existing profiles. No catalogue ID, skill pin, install command or source-observation date changes.

## 8 December: review the security intent too

The existing `review-5` packet recipe adds reviewed threats/countermeasures and a hidden-reference comparison for security-relevant changes. This is our adaptation of the [Clover study](../../verification/sources.md#security-review-context-2026), not a new claim about attributed profiles or a vendor installation. Preserve the distinction between specified behaviour and verified implementation. Catalogue IDs, skill pins, source observations and other recipes remain unchanged.

## 9 December: audience and persistent-work boundaries

The existing `context-3` recipe adds conditional checks for selected shared/persistent agents: caller/audience changes, delayed execution and shutdown across active, queued and future work. These are our coding adaptations of [LangChain's reported design](../../agent-patterns/sources.md#persistent-agent-authority-2026), not new profile attributions, a vendor installation or provisioning of unselected integrations. All catalogue identities, source observations, skill pins and other recipes remain unchanged.

## 10 December: Cloudflare security-audit harness

`verify-cloudflare-security-audit` adds the separately pinned public harness, with its full-folder assets, prerequisites, host checks and source-only/reproduction distinction. No audit runs during setup verification. The private fleet and reported internal workflow remain separate from the installable artifact. All 188 prior items/recipes and 52 supplemental skill pins are preserved. [Cache and revision](../../companies/cloudflare/sources.md#s05).

## 11 December: Vibe migration adaptation

`build-uber-vibe-migration` is an internal-system pattern, not an installable platform. The scoped recipe separates staging, restoration, release path and destructive-action confirmation. All 189 earlier items/recipes and 52 skill pins remain intact. [Case](../../companies/uber/sources.md#s05).

## 12 December: retest safety after harness changes

The existing `learn-3` recipe adds benign allowed/denied checks after selected model, prompt or tool-interface changes. This is our adaptation of the [harness-safety preprint](../../verification/sources.md#harness-safety-transfer-2026), not a new claim about attributed profiles or a benchmark installation. All 190 catalogue IDs, 259 source associations, other recipes and skill pins remain unchanged.

## 13 December: specification checks need an execution boundary

The existing `define-3` recipe now separates active product scope, approval guidance, structural/path checks and executed behaviour, including a missing-specs case. This is a local adaptation of the [corrected Tessl source findings](../../context-engineering/sources.md#tessl-current-scope-2026), not new profile evidence or a guessed installation. Catalogue IDs, source observations, skill pins and all other recipes are preserved.

## 14 December: check required steps separately

The existing `context-6` recipe adds observable rule triggers, event order and separate not-triggered/followed/violated/unknown results. This is our local adaptation of the [process-adherence preprint](../../verification/sources.md#process-adherence-2026), not new evidence about attributed profiles, a benchmark installation or permission enforcement. All 190 catalogue IDs, 259 associations, other recipes and skill pins are preserved.

## 15 December: source-linked lessons from closed work

The existing `context-8` recipe adds relevance and authority checks for lessons from closed/rejected work. This is our adaptation of [Pain2PR](../../companies/coinbase/sources.md#s04), not a Coinbase installation or new attribution to other profiles. All IDs, skill pins and other recipes remain intact.

## 17 December: validate owned benchmark fixtures

The existing `learn-3` recipe adds task-oracle validation, an answer-free candidate snapshot and separate gate/quality/cost results. This adapts [UberBench](../../companies/uber/sources.md#s06); it does not install a private dataset/runtime or add a new practice attribution to other profiles. All IDs, skill pins and other recipes remain intact.

## 18 December: tenant-readiness pattern

`ship-microsoft-tenant` adds a scoped local adaptation of [Microsoft Digital’s case](../../companies/microsoft/sources.md#s04), with optional relevance checks and disposable negative cases. It does not install an internal agent or authorise a deployment. All prior 190 recipes, catalogue IDs and 52 skill pins remain intact.
