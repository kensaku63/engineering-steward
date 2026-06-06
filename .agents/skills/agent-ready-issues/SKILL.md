---
name: agent-ready-issues
description: PRD、計画、長文 spec を、AFK/HITL、blocked by、execution wave、acceptance criteria、verification 付きの agent-ready issue 群へ分解する skill。Use when converting a plan into implementation issues or preparing work for autonomous coding agents.
---

# Agent-Ready Issues

計画を、実装 agent が独立して拾える縦切り issue に変換する。

## References

Read before shaping:

- `knowledge/issue-readiness-rubric.md`
- `knowledge/operating-principles.md`
- `knowledge/adr-lifecycle.md`
- `knowledge/steward-workspace-setup.md`
- `knowledge/domain-doc-policy.md`
- `knowledge/feedback-loop-policy.md`
- relevant project docs and source PRD

## Process

### 1. Understand the source

Extract:

- problem statement
- user-visible goal
- non-goals
- resolved decisions
- unresolved decisions
- external constraints
- likely verification routes

If major human decisions remain, route to `grill-and-clarify` before issue creation.

If publishing to a tracker is requested, confirm `setup-steward-workspace` artifacts exist before drafting tracker-specific output.

### 2. Draft vertical slices

Each issue should be a thin vertical slice, not a horizontal layer.

Good:

- "User can reset password from request through confirmation email and successful login."

Bad:

- "Create database table."
- "Build frontend form."
- "Add API endpoint."

Layer-specific work can exist inside a slice, but the issue title and acceptance criteria should describe end-to-end behavior.

### 3. Mark AFK / HITL

For each slice:

- `AFK`: agent can proceed without human judgement.
- `HITL`: human decision, review, credential, design choice, or external approval is required.

Do not hide HITL decisions inside AFK issues.

### 4. Build dependency graph

For each slice, list blockers.

Then derive execution waves:

- Wave 1: no blockers.
- Wave N: blockers are all in earlier waves.
- Within each wave, order by unlock value.

### 5. Quiz the user on the breakdown

Before publishing or calling the set final, show a compact numbered list:

- title;
- Type: AFK / HITL;
- blocked by;
- wave;
- user story or behavior covered.

Ask:

- Does the granularity feel right?
- Are dependencies correct?
- Should any slices be merged or split?
- Are AFK/HITL markings correct?

Iterate until approved, unless the user only asked for a draft artifact.

### 6. Produce the issue set

Do not publish to an external tracker unless explicitly asked and configured. Artifact-first output is the default.

Use this template per issue:

```md
## {Issue title}

Type: AFK | HITL
Wave: N
Blocked by: None | {issue title/reference}

### Goal

### Context

- Known facts:
- Resolved decisions:
- Assumptions:

### What to build

Describe the observable end-to-end behavior.

### Acceptance criteria

- [ ] ...
- [ ] ...

### Verification

- Command or check:
- Expected result:

### Agent notes

- Suggested starting points:
- Do not change:
- Human decisions already made:
```

### 7. Review the set

After drafting, summarize:

- number of AFK issues
- number of HITL issues
- waves
- riskiest issue
- decisions still unresolved
- whether the parent plan should remain open

Ask for approval before publishing to any tracker.
Do not close or modify a parent issue unless explicitly asked.

## Readiness checks

Before calling an issue agent-ready:

- acceptance criteria are observable;
- verification exists or can be created;
- issue can be completed without mid-task human judgement;
- dependencies are explicit;
- scope is narrow enough to review;
- assumptions are named.
- feedback loop or verification route is explicit.

## Common pitfalls

- Splitting by technical layer instead of behavior.
- Creating many "Blocked by: None" issues without waves.
- Leaving parent issue pickable after decomposition without a note.
- Copying PRD prose into every issue.
- Omitting verification.
- Treating proposed ADRs as accepted constraints.
