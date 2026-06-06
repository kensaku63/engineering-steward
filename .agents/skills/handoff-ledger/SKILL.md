---
name: handoff-ledger
description: session 終了、別 agent への引き継ぎ、長い作業の分岐・合流時に、handoff receipt と再確認点を含む引き継ぎ文書を作る skill。Use when handing work to another agent, preserving context across sessions, or closing a session with reusable learning candidates.
---

# Handoff Ledger

handoff は要約ではなく、次の agent が安全に再開するための ledger である。

## References

- `knowledge/handoff-receipt-format.md`
- `knowledge/compound-learning-policy.md`
- `knowledge/operating-principles.md`
- `knowledge/adr-lifecycle.md`

## Process

### 1. Determine handoff target

Clarify:

- target agent or future session;
- project;
- repo / branch / worktree;
- whether this is continuation, delegation, or closeout.

### 2. Capture live state

Where possible, verify:

- branch and dirty state;
- last relevant command and result;
- latest issue / PRD / project doc state;
- artifact freshness;
- blocked external services.

If not verified, write `Not verified`.

### 3. Separate fact from compressed context

Use these labels:

- `Verified`: checked in this session.
- `Reported`: user or previous handoff said it.
- `Assumed`: reasonable but not checked.
- `Proposed`: planned but not implemented.
- `Accepted`: implemented or project-standard.

### 4. Write handoff

```md
# Handoff: {short title}

## Receipt

- Source session:
- Target agent/session:
- Project:
- Repo/worktree:
- Branch:
- Created at:
- Last verified command:
- Last verified result:
- Confidence: high | medium | low

## Current goal

## Completed

## Decisions compressed into this handoff

- Decision:
  - Status: proposed | accepted | rejected | unknown
  - Evidence:

## Pending

## Must recheck live before acting

- git status / branch
- latest issue or project doc comments
- current test result
- generated artifact freshness
- access to required services

## Risks

## Suggested next skill

## Copy-paste prompt for next agent

```
You are continuing from a handoff. First read this handoff, then recheck the live state listed under "Must recheck live before acting" before making changes.
```
```

### 5. Learning candidates

If the session produced reusable learning, append:

```md
## Learning candidates

### Candidate 1

- Type: correction | convention | decision
- Promotion: promote | hold | reject
- Trigger:
- Better behavior:
- Safe to store: yes | no
```

Do not promote private data, secrets, raw logs, or one-off preferences.

## When to save to memory vs knowledge

- `memory/`: unfinished state, near-term continuation notes.
- `knowledge/`: reusable policy, convention, correction, or decision.
- chat only: one-off summary that does not need persistence.

## Quality bar

A good handoff:

- tells the next agent what to do first;
- says what was actually verified;
- names stale risks;
- separates proposed decisions from accepted facts;
- gives a copy-paste prompt;
- avoids secrets and private data.
