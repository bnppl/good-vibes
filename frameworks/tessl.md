---
title: "Tessl"
parent: "SDD Frameworks"
nav_order: 3
last_updated: 2026-12-13
last_read: null
status: unread
---

<a id="tessl-framework--spec-registry"></a>

# Tessl: skills, registry and the historical Framework

{: .hook }
> **Check which Tessl product a source describes before adopting its workflow.**
>
> The old spec-as-source Framework is historical. Current documentation describes agent enablement, skills, registry packages and automation. Useful context still needs behavioural verification.

**Current scope, inspected 13 December 2026:**

- Tessl's [CLI 0.50.3 changelog](https://docs.tessl.io/changelog-cli#0503), dated 14 November 2025 and updated 27 November, says Framework development was paused and its functionality removed from the rebuilt CLI. This is an older correction newly incorporated here, not a December launch.
- The [current product page](https://tessl.io/) describes skills, loops and factories. These are vendor-described capabilities; no platform was installed or independently evaluated here.
- The public [SDD methodology tile](https://github.com/tesslio/spec-driven-development-tile/tree/b8fdff700a5df98386d82d29f1ef3dc783092daf) v2.0.1 provides specification and review guidance. Its instructions are not a hard approval gate, and valid metadata or file links do not prove correct behaviour. [Inspection record](../context-engineering/sources.md#tessl-current-scope-2026).

{: .try-it }
> On a disposable module, agree one behaviour independently, link its test and run it. Deliberately break the behaviour while leaving links valid. Also check what happens when the specs directory is absent. This is our proposed exercise, not an executed Tessl result.

## Deep dive

## Overview

Tessl's registry distributes reusable agent context. The current site also describes skills, loops and factories; availability and access depend on the selected product and current setup. A library-context package, an SDD methodology tile and a hosted automation are different artifacts. None alone establishes that a generated implementation meets your requirements.

Earlier versions explored specs as the source of generated code. Keep those historical examples separate from current installation advice. The earlier survey's numeric effectiveness rating and claim that library specs prevent hallucinations were unsupported; they are withdrawn. The previous claim that Tessl uniquely proves this approach is also withdrawn.

## How It Works

At the inspected [revision](https://github.com/tesslio/spec-driven-development-tile/blob/b8fdff700a5df98386d82d29f1ef3dc783092daf/README.md), the methodology tile guides requirement gathering, spec writing, work review and verification. Specs have `targets` and `[@test]` links. The `spec-before-code` rule asks for stakeholder approval, with explicit trivial-change and emergency exceptions.

Inspection of `validate-specs.sh` and `check-spec-links.sh` found structural/frontmatter and path checks. Both exit successfully when the specs directory is missing; they do not execute the linked tests. Those scripts therefore cannot prove complete specification coverage, approval, or behavioural correctness. They were read, not run. The MIT-licensed tile snapshot is dated 30 March 2026; this does not date every current hosted feature.

## Pros

- Published methodology instructions and scripts can be inspected at a coherent revision.
- Requirement-to-test links make intended coverage easier to review, when the tests and expectations are checked independently.
- Registry packages can carry reusable context across supported agent hosts; verify actual discovery and permissions on the selected host.

## Cons

- Guidance can be ignored or misapplied; an instruction to obtain approval is not an enforced write boundary.
- Structural checks can pass without demonstrating the intended behaviour, including a missing-specs case in this snapshot.
- Hosted features, access and current CLI behaviour require their own verification. No comparative effectiveness or production-security result is established here.

## January 2026 Repositioning

This heading previously carried an unverified claim about restricting spec-as-source to 20–30% of a codebase. That claim is withdrawn. The official November 2025 changelog already documents pausing the Framework and removing its functionality from the rewritten CLI. It does not support that percentage-based policy. Read current documentation instead of treating the earlier speculation as product guidance.

## Motivational Argument

Use Tessl as one possible way to distribute and evaluate context when that is an observed project need. First inspect the selected artifact, its owner, revision, host requirements and checks. Compare with a small repository-owned baseline. Keep review of intent, actual test execution and authority to change or publish work explicit.

## Learn on the go

- [Official CLI history](https://docs.tessl.io/changelog-cli#0503) — the Framework pause/removal notice; historical, not a current install recommendation.
- [Current product and docs](https://tessl.io/) — vendor-described skills, loops and factories.
- [Pinned SDD tile README](https://github.com/tesslio/spec-driven-development-tile/blob/b8fdff700a5df98386d82d29f1ef3dc783092daf/README.md) — methodology, scripts and limits inspected here; no installation or effectiveness claim.
- [Source findings and revision](../context-engineering/sources.md#tessl-current-scope-2026).
