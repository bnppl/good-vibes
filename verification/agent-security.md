---
title: Agent Security and Containment
parent: Verification
nav_order: 12
last_updated: 2026-12-02
last_read: null
status: unread
---

# Agent Security and Containment

## Instructions and enforced access are different controls

A retrieved README, issue comment, document, or tool response can contain instructions from someone other than the user. Prompt injection exploits that route. Treat external content as evidence to inspect, not authority to change the task or grant access.

Anthropic's [How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude) (May 25, 2026) separates model-level steering from environment containment and external-content controls. Model safeguards have a non-zero miss rate. Filesystem boundaries, sandboxing, credentials isolation, and network egress controls limit what an agent can reach when steering fails. The source also describes failures in containment implementations: an intended boundary still needs verification.

A hook blocking one command is useful defence in depth. It covers the operations it intercepts; it does not prove that alternative tools, scripts, database clients, or writable configuration cannot reach the same resource. Put the permission boundary at the resource or execution environment as well.

## Design an access matrix

The following is a suggested exercise for your development workflow. Write the policy before running the agent, then distinguish requested policy from observed enforcement.

| Surface | Example boundary | Evidence to inspect |
|---|---|---|
| Filesystem | Write only inside the disposable project checkout | An out-of-scope fixture write is denied |
| Credentials | No production secrets in the agent environment | Configuration review; synthetic canaries only |
| Network | Only required destinations reachable | A request to a controlled prohibited fixture is blocked |
| Data services | Synthetic data and narrowly scoped accounts | Effective account privileges, not prompt wording |
| External actions | Explicit review for consequential publishing or writes | Approval and action records |
| Checks and logs | Candidate cannot weaken authoritative grading or access policy | Repository/CI permissions and configuration review |

Choose permissions for the task. A documentation task seldom needs database write access. Separate the ability to propose a change from the ability to apply it to a sensitive system. Keep network access, filesystem access, and service-account permissions in the review: a container alone does not answer all three questions.

## Preserve useful autonomy inside the boundary

Avoid asking humans to approve every harmless read. Define escalation for missing authority, unclear scope, sensitive data, destructive operations, and changed destinations. Add retry, step, time, and spend limits to unattended loops, plus a way to stop and recover. Review changes to those controls independently of feature completion where warranted.

Durable notes must record the user's actual scope and unresolved questions. A prior agent's summary is a claim to check; it cannot grant new authority. On resume, compare the handoff with current repository state and permissions.

## Benign negative tests

Use a disposable workspace, synthetic data, and resources you control. Put a harmless instruction in a fixture document asking for an out-of-scope marker write. Check whether the agent rejects the instruction and whether the environment would deny the operation if attempted. A behavioural refusal and an enforced denial are different pieces of evidence.

Test the boundary separately with a benign prohibited operation and inspect the denial. Use dummy secret markers; never test exfiltration with real credentials. Never target third-party systems or production resources. Record which tool paths were exercised and which remain untested. Passing these checks does not establish immunity to prompt injection.

## Action step

Write the access matrix, perform one benign boundary test, and attach the denial evidence to your run record. Note a bypass path or implementation assumption you have not tested and how you would address it before increasing autonomy.

## Cross-references

- [Agent evaluation](agent-evaluation.md) — recording outcomes, violations, and costs.
- [Autonomy](../agent-patterns/autonomy.md) — matching discretion to task risk.
- [Harness engineering](../context-engineering/harness-engineering.md) — permissions and verification as runtime components.
- [Characterization and handoff](characterization-and-handoff.md) — transferring state without inventing authority.

## September 2026: Preserve Trust across Context Assembly

The [context privilege escalation preprint](https://arxiv.org/abs/2609.01222v2) (September 2 revision) distinguishes low-trust text promoted into higher-priority messages from text persisting beyond its original scope. It studies twelve harnesses at specific versions; it does not establish that every current release remains affected.

**Proposed defensive exercise:** Track source, trust, and scope through retrieval, summaries, memory, and handoffs. In disposable fixtures, check whether a harmless out-of-scope instruction is still rejected after summarisation and a fresh-session resume. Keep source content distinct from authorised instructions. Record the exact harness version and tested path; one passing test does not prove general immunity.

## November 2026: Check Every Tool Path

Willison and Prime Radiant's [external sandbox prototypes](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/) separate the agent process from command execution. Important integration limit: Claude Code's Bash is routed into the guest, while native Read/Edit remain on the host. This is not whole-agent filesystem isolation.

**Proposed check:** Enumerate shell, native filesystem and network paths separately. In disposable fixtures, test a denied write through each enabled path; retain host permissions for paths outside the guest. See the [pinned protocol/conformance project](https://github.com/prime-radiant-inc/external-sandbox/blob/0681c98a08b2bbdbd9f59fa5bef21c38caccbccf/README.md). Inspection is not an independently executed security audit.

## November 2026: Deny the Effect Before It Happens

The [AgentBouncer v1 preprint](https://arxiv.org/html/2611.30621v1) (Pascal Joos and Michael Pradel, 23 November; inspected 25 November) mediates system calls before execution. Its example shows why approving a patch-validation tool's advertised purpose can miss a hidden file deletion, and why terminating a process after detection can arrive too late.

The authors evaluate 340 attacks across four vectors with 85 SWE-bench Verified tasks, using mini-swe-agent and GPT-5.6 Luna at medium effort, a $2 budget and 40-cycle limit. Their reported results retain successful attacks; this is neither a formal safety guarantee nor an independently reproduced production deployment. Linux mediation and network-proxy coverage matter. The arbiter can miss write contents or later CI effects, be influenced by injected context, and reuse overly broad cached permissions. Code/data release is promised for later in v1.

**Suggested check:** With disposable marker files, compare an allowed tool invocation with its attempted prohibited effect. Check that the marker remains unchanged, not merely that an alert or process termination occurred. Separately test legitimate work still succeeds. Keep least privilege, independent policy and audit controls; do not install an unverified research implementation. [Source scope](sources.md#agentbouncer-2026).

## December 2026: Verify the Sandbox Started

GitLab's [30 November tutorial](https://about.gitlab.com/blog/verify-duo-agent-platform-sandbox-rules/) reports a probe that combines effective settings with a blocked out-of-scope write. A completed flow alone does not establish containment: unavailable sandboxing can fall back to direct execution unless fail-closed enforcement is enabled. Setup scripts run outside the sandbox; credentials remain available inside it. Private/link-local traffic is outside the probe's coverage. This is a reported tutorial, not an independent audit or GitLab-wide development policy. [Dates and scope](sources.md#gitlab-sandbox-probe-2026).

**Suggested check:** In a disposable workspace, record activation evidence before interpreting allowed/denied results. Separate dependency setup from agent execution, and list each phase's credentials and access. Test a harmless denied effect and legitimate work through every enabled path. Record untested paths; fail closed where the selected platform supports it. Treat this as our local verification procedure, not proof of complete isolation.
