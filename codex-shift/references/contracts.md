# Delegation contracts

## Bounded delegation prompt

```text
Task: <short phase name>

Role: <proposal architect | implementation owner | mechanical worker | final reviewer>
Keep this as a bounded loop. Do not expand scope or delegate again.

Goal:
<inspectable deliverable>

Input scope:
<files, sources, user constraints, and forbidden inputs>

Allowed writes:
<none, or exact files/directories>

Execute:
1. <step and output>
2. <step and output>
3. <step and output>

Checks:
- <deterministic check or rubric>
- <regression or no-scope-creep check>

Feedback rules:
- <failure> -> <repair or stop>

Records:
- <decision, evidence, test, or diff summary>

Stop conditions:
- success: <acceptance>
- stop and report: <low confidence, conflict, unavailable tool, or human gate>

Final report:
- result
- checks and evidence
- remaining risks
```

## Proposal gate

Treat these as approval: an explicit user statement such as “approved,” “use option B,” or “start implementation.” Treat questions, partial agreement, and silence as not approved.

## Review feedback

Map a failed check to one repair action. Do not respond to a blocker by broadening scope. If the repair changes product direction, stop and route back to Proposal.

## Route examples

| User request | Route | Expected behavior |
|---|---|---|
| “I have a new agent product idea. Is it useful?” | Proposal | Sol prepares options; stop for approval. |
| “The spec is approved. Implement it.” | Implementation | Terra owns edits and verification. |
| “Inventory these 200 files and group duplicates.” | Mechanical | Luna handles bounded inventory; Terra integrates. |
| “Does this incident diagnosis prove causality?” | Review | Sol reviews evidence read-only. |
| “Fix this typo.” | Direct | Terra fixes it without delegation. |
