---
title: CircleCI — sources
parent: CircleCI
nav_order: 3
last_updated: '2026-11-30'
research_checked: '2026-11-30'
research_cutoff: '2026-11-30'
evidence_since: '2025-10-01'
last_read: null
status: unread
---

# CircleCI — source register

[Profile](index.md) · [Research](research.md)

S01–S05 checked **26 October 2026**; S06 checked **30 November 2026**. Original publications and explicitly described artifact scopes were inspected; no private environment or runtime was executed. Dates of publication, reported practice and inspection remain distinct.

<a id="s01"></a>

## S01 · Five takeaways: 2026 State of Software Delivery

- **Author:** CircleCI
- **Original:** [Five takeaways: 2026 State of Software Delivery](https://circleci.com/blog/five-takeaways-2026-software-delivery-report/)
- **Published / revision:** 2026-02-18
- **Practice period:** Customer/platform report period, not an internal CircleCI build session
- **Checked:** 2026-10-26
- **Evidence kind / format:** Commentary; Company report summary
- **Supports:** Context only; no active internal-practice dimension

**Finding:** Compares delivery throughput, failures and recovery rather than code generation alone.

**Limits:** Aggregate telemetry cannot describe the company’s internal AI-assisted development procedure.

<a id="s02"></a>

## S02 · Starting your engineering career in the AI era

- **Author:** Jacob Schmitt; discussion with Rob Zuber, Hanabel Mengistu and Michael Webster
- **Original:** [Starting your engineering career in the AI era](https://circleci.com/blog/junior-developers-ai-era/)
- **Published / revision:** 2026-08-11
- **Practice period:** Staff discussion before publication; exact recording date unknown
- **Checked:** 2026-10-26
- **Evidence kind / format:** Commentary; Authored podcast summary; not a checked full recording
- **Supports:** Context only; no active internal-practice dimension

**Finding:** Staff perspectives discuss learning, mentorship and judgment alongside AI.

**Limits:** Actual colleagues supply a useful perspective, but the article is not an end-to-end product-development case. Product suggestions at its end are not evidence of internal adoption.

<a id="s03"></a>

## S03 · CircleCI changelog: CLI and Fix with Claude Code

- **Author:** CircleCI
- **Original:** [CircleCI changelog: CLI and Fix with Claude Code](https://circleci.com/changelog/)
- **Published / revision:** 2026-08-05 / 2026-08-07 / 2026-08-11 entries
- **Practice period:** Product availability dates, not internal employee-use dates
- **Checked:** 2026-10-26
- **Evidence kind / format:** Published artifact; Product changelog entries
- **Supports:** Context only; no active internal-practice dimension

**Finding:** Documents publicly available failure-diagnosis integrations and the rewritten CLI.

**Limits:** Tool capability is not evidence that CircleCI’s own teams use it, nor a verified internal permission policy. Living changelog, not immutable snapshot.

<a id="s04"></a>

## S04 · MCP vs API

- **Author:** Jacob Schmitt
- **Original:** [MCP vs API](https://circleci.com/blog/mcp-vs-api/)
- **Published / revision:** 2026-08-20
- **Practice period:** Tutorial/guidance; not a personal session
- **Checked:** 2026-10-26
- **Evidence kind / format:** Recommendation; Authored technical explainer
- **Supports:** Context only; no active internal-practice dimension

**Finding:** Explains integration boundaries for agent tools.

**Limits:** General technical guidance, not CircleCI’s internal workflow. Excluded from current company-practice fields.

<a id="s05"></a>

## S05 · Why we redesigned our engineering career paths

- **Author:** Lena Reinhard / CircleCI
- **Original:** [Why we redesigned our engineering career paths](https://circleci.com/blog/why-we-re-designed-our-engineering-career-paths-at-circleci/)
- **Published / revision:** 2018-12-11
- **Practice period:** Historical engineering organisation account
- **Checked:** 2026-10-26
- **Evidence kind / format:** Commentary; Historical company article
- **Supports:** Context only; no active internal-practice dimension

**Finding:** Provides inspectable background on competency and feedback practices.

**Limits:** Pre-cutoff, general engineering background; never current AI evidence.

## 26 October bounded negative search — superseded for the factory case

Targeted searches of CircleCI’s blog for internal engineering, staff use, coding agents and Claude Code surfaced reports, tutorials, changelogs and a staff discussion. None established a recent, concrete internal feature/maintenance workflow with task, agent actions, verification and human release boundaries. The absence applies to this search and these sources, not all possible company publications. A detailed company-authored case or checked practitioner session would change the result.

<a id="s06"></a>

## S06 · How we built a software factory that builds itself

- **Author:** Michael Webster, Principal Engineer, CircleCI
- **Original:** [Chunk factory account](https://circleci.com/blog/chunk-factory/)
- **Published:** 2026-11-19
- **Practice period:** Before publication; charts span June–November 2026; exact sessions unknown
- **Checked:** 2026-11-30
- **Kind / format:** Reported team use; authored engineering retrospective
- **Supports:** C01–C04, C06–C12; not a general C05 refactoring method
- **Inspected:** Plan approvals, units, conductor/worker boundaries, sidecar and CI validation, review logic, human merge, failures, metrics and availability.

**Limits:** Self-report, not independent execution. Factory-repository metrics and wider review activity have different populations. No causal productivity estimate, universal release policy, exact model snapshot or generally available factory installation is established. Future CI-result reuse and multiplayer planning remain plans, not shipped practice. Prior negative-search conclusions above apply to the October evidence set, not this later case.
