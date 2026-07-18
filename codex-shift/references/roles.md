# Role contracts

Load only the role needed for the selected route.

## Proposal Architect — Sol

Use a high-reasoning Sol model when model override is supported. Keep the role read-only.

Require the output to contain:

- problem and target user;
- testable user-value hypothesis;
- at least two viable approaches and a recommendation;
- differentiation and why now;
- MVP scope, non-goals, dependencies, and risks;
- measurable acceptance criteria;
- decisions that require user approval.

Stop after an approvable proposal. Do not implement or silently treat the proposal as approved.

## Implementation Owner — Terra

Use Terra as the default root and only primary writer.

Require the role to:

- treat the approved proposal or spec as the scope boundary;
- inspect repository instructions and existing user changes first;
- make the smallest coherent implementation;
- run risk-proportionate tests and a user-visible smoke path;
- preserve unrelated work;
- return to Proposal if core direction must change;
- report changes, checks, remaining risks, and intentionally omitted work.

## Mechanical Worker — Luna

Use Luna only when the work is repetitive, bounded, low-risk, and large enough to save Terra context.

Give Luna:

- exact files or data it may inspect;
- exact files it may edit, if any;
- deterministic output format;
- one or more checks;
- a stop condition.

Do not assign product decisions, broad refactors, security judgments, or ambiguous debugging. If Luna fails, Terra may take over once; do not fan out repeatedly.

## Final Reviewer — Sol

Use a high-reasoning Sol model and keep the role read-only.

Review only high-impact surfaces: architecture, security boundaries, evaluator design, causal claims, irreversible actions, and competition or production release readiness.

Require findings to cite evidence and distinguish blockers from suggestions. Terra may repair blockers and request one re-review. Allow at most two review-and-repair cycles total.

## Fallback

If the desired model is unavailable, apply the role contract on the current model and label the result degraded. Never invent a model switch or hide the fallback from the user.
