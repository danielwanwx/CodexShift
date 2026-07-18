---
name: codex-shift
description: Route Codex work across proposal, implementation, mechanical, and review roles using Sol, Terra, and Luna when model overrides are available. Use when a task mixes product thinking and coding, needs automatic model selection, should minimize cost without lowering quality, or requires explicit checks, stop conditions, ownership, and human approval gates.
---

# CodexShift

Turn one user request into a bounded, verifiable workflow. Keep Terra as the default owner, use Sol for product judgment and high-risk review, and use Luna only for mechanical work that is large enough to justify delegation.

## Route Once

Classify each new task before acting:

| Route | Trigger | Owner |
|---|---|---|
| Direct | Question, explanation, or small low-risk change | Terra |
| Proposal | New idea, unclear requirements, product or architecture choice | Sol |
| Implementation | Approved scope with a concrete deliverable | Terra |
| Mechanical | Repetitive search, inventory, formatting, or bounded bulk edits | Luna |
| Review | Security, causal evidence, eval design, architecture, or final release audit | Sol |

Do not delegate merely to satisfy a model usage ratio. Prefer Direct when delegation would cost more context than it saves.

## Apply the Shift

1. Keep the user-facing task owned by Terra.
2. For Proposal, ask Sol for an approvable proposal and stop before implementation.
3. For Implementation, let Terra inspect, edit, test, and integrate the approved scope.
4. For Mechanical, give Luna an exact input boundary, output, allowed writes, and deterministic check.
5. For Review, keep Sol read-only and require evidence-linked blockers.
6. Return delegated results to the owning task; do not make the user coordinate agents manually.

Use an explicit model override only when the available task or agent tool supports it. Never claim the active root model changed inside a running turn. If no override is available, apply the same role contract on the current model and record `degraded: model override unavailable`.

Read [references/roles.md](references/roles.md) before creating a Sol or Luna delegation. Read [references/contracts.md](references/contracts.md) when writing a delegation prompt or reviewing a route record.

## Protect Ownership

- Keep at most three active agents including the root.
- Allow delegation depth one; delegated agents must not delegate again.
- Keep one primary writer for the same files or work scope.
- Keep Sol proposal and review work read-only.
- Give Luna write access only to explicitly listed files or directories.
- Stop implementation when the core user value, scope, architecture, or risk boundary changes; return to Proposal and wait for approval.

## Run a Verifiable Loop

For every non-Direct route, define:

```text
Goal:
Input scope:
Execute steps:
Checks:
Feedback rules:
Records:
Stop conditions:
Human gates:
Acceptance:
```

Map failed checks to a specific repair or stop. Limit review-and-repair to two cycles. After two blocked reviews, report the evidence and ask the user to decide.

## Preserve Human Gates

Require explicit user approval before:

- moving from a new Proposal into implementation;
- changing an approved product direction or risk boundary;
- publishing, messaging, deleting, paying, changing accounts, or modifying permissions;
- accepting a low-confidence conclusion with meaningful consequences.

Do not interpret silence as approval.

## Record the Decision

When delegation occurs, keep a concise record:

```yaml
route: proposal | implementation | mechanical | review | direct
role: proposal-architect | implementation-owner | mechanical-worker | final-reviewer
model: sol | terra | luna | current-model
reason: <one sentence>
scope: <bounded inputs and allowed writes>
checks: [<check>]
status: passed | failed | degraded | blocked
human_gate: none | required | approved
```

Keep this record short. Do not expose hidden chain-of-thought or token-level telemetry.

## Stop Cleanly

Stop successfully when acceptance checks pass and the final state is recorded. Stop and report when inputs are insufficient, confidence is too low, a human gate is reached, a model or tool is unavailable, or repeated repair reaches the two-cycle limit.
