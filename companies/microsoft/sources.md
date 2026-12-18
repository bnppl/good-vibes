---
title: Microsoft — sources
parent: Microsoft
nav_order: 3
last_updated: '2026-12-18'
research_checked: '2026-12-18'
research_cutoff: '2026-12-18'
evidence_since: '2025-10-01'
last_read: null
status: unread
---

# Microsoft — source register

[Profile](index.md) · [Research](research.md)

S01–S03 were checked **26 October 2026**; S04 was checked **18 December**. Original publications and explicitly described artifact scopes were inspected; no private environment or runtime was executed. Dates of publication, reported practice and inspection remain distinct.

<a id="s01"></a>

## S01 · Adoption and Impact of Command-Line AI Coding Agents

- **Author:** Emerson Murphy-Hill, Jenna Butler, Alexandra Savelieva (Microsoft)
- **Original:** [Adoption and Impact of Command-Line AI Coding Agents](https://arxiv.org/html/2607.01418v1)
- **Published / revision:** 2026-07-01
- **Practice period:** January 5–April 29 2026; not the October tool estate
- **Checked:** 2026-10-26
- **Evidence kind / format:** Reported company use; Research paper; full HTML methods and disclosure
- **Supports:** C01, C02, C06, C09, C12

**Finding:** Studies CLI adoption and PR throughput; research authors also disclose assisted analysis-code creation with human responsibility.

**Limits:** Observational, selected cohorts; PR output does not establish software quality or value. Later licensing changes make the period material.

<a id="s02"></a>

## S02 · VS Code Copilot Instructions

- **Author:** microsoft/vscode maintainers
- **Original:** [VS Code Copilot Instructions](https://github.com/microsoft/vscode/blob/c480e9e49e2a116c458518ecbdec56d50e4af3d2/.github/copilot-instructions.md)
- **Published / revision:** 2026-10-12 (pinned revision)
- **Practice period:** Artifact at revision; session execution not observed
- **Checked:** 2026-10-26
- **Evidence kind / format:** Published artifact; Pinned repository instruction artifact
- **Supports:** C04, C05, C08

**Finding:** Documents repository layers, scoped validation, existing commands and reusable coding conventions.

**Limits:** The file is evidence of published instructions, not runtime compliance or a Microsoft-wide mandatory process. Commit c480e9e49e2a116c458518ecbdec56d50e4af3d2 was verified through repository metadata.

<a id="s03"></a>

## S03 · Azure Functions: AI-assisted customer-related incidents

- **Author:** Microsoft Apps on Azure blog
- **Original:** [Azure Functions: AI-assisted customer-related incidents](https://techcommunity.microsoft.com/blog/appsonazureblog/from-coding-agents-to-cloud-automation-ai-assisted-customer-related-incidents-in/4516112)
- **Published / revision:** 2026-05-20
- **Practice period:** Not established from accessible excerpt
- **Checked:** 2026-10-26
- **Evidence kind / format:** Commentary; Search-index excerpt only; article body unavailable
- **Supports:** Context only; no active internal-practice dimension

**Finding:** Identifies an additional operational case to investigate.

**Limits:** The body returned no usable text. No comparison claim relies on guessed details.

<a id="s04"></a>

## S04 · Deployment by default, governance by design

- **Author / original:** Julia Guthrie, [Microsoft Inside Track](https://www.microsoft.com/insidetrack/blog/deployment-by-default-governance-by-design-using-ai-to-speed-up-feature-releases-at-microsoft/), **17 December 2026**. **Inspected:** 18 December, full original body retrieved directly after web retrieval failed. Read the former process, agent, policy window, administration, audit correction, trial metrics and future work. No private configuration, agent or tenant action was executed.
- **Practice:** July–September guided trials; product teams directed to this entry point from **1 October 2026**. **Kind:** Stated · Reported team use, scoped to Microsoft Digital first-party feature enablement in its own corporate tenant. Supports C10/C11 and the partial assurance route; it does not describe a code-authoring or merge pipeline.
- **Findings:** The internal First Party Enablement Agent checks submitted material against owner-defined requirements and recommends approval or routes exceptions. Policy owners can stop, condition or require rollback. Eligible requests can proceed without formal sign-off after the bounded review window, but only without an active stop and with operational readiness. Administrators confirm, apply and verify required tenant settings before activation.
- **Failure:** An early audit found an approval recommendation with an unclear product description; the team added clarification checks. The account does not establish their measured effectiveness or universal compliance.
- **Limits:** Recommendation is not activation; silence is not approval; the 24-hour window is not a deployment SLA. Trial recommendation rates came from guided white-glove submissions, not a steady-state or causal speed study. A higher automation target and policy checks embedded directly in development are future work. The internal agent is not an installable Microsoft product; exact model/runtime/permission configuration and independent enforcement tests are unknown.
