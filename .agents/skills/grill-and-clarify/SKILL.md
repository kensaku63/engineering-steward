---
name: grill-and-clarify
description: 実装前に、曖昧な feature、設計相談、仕様分岐、用語のズレを一問ずつ確認し、agent-ready な判断へ整える skill。Use when a plan is not ready for implementation, when terminology is fuzzy, or when human decisions must be resolved before issue creation.
---

# Grill and Clarify

実装前のズレを潰す。質問攻めそのものが目的ではなく、agent-ready な brief / PRD / issue に変換できる状態にすることが目的。

## Inputs

- User request or draft plan.
- Existing project docs, if available.
- Relevant code, if the answer can be found there.
- `knowledge/operating-principles.md`
- `knowledge/adr-lifecycle.md`
- `knowledge/domain-doc-policy.md`

## Process

### 1. Read before asking

質問する前に、既存情報から答えられることを確認する。

- README / AGENTS / CLAUDE
- domain docs / CONTEXT docs
- setup artifacts under `docs/agents/` or project shared docs
- ADRs and their status
- existing issue / PRD / handoff
- relevant code paths

### 2. Build the decision tree

次を分ける。

- already known facts
- assumptions
- unresolved decisions
- human-only decisions
- implementation details that can be left to the implementation agent

### 3. Ask one question at a time

一度に複数質問しない。各質問には推奨回答を添える。

```md
## Question 1

{one precise question}

Recommended answer: {your recommended answer and why}

Why this matters: {what downstream issue/brief/test would change}
```

### 4. Sharpen language

曖昧語や衝突する用語があれば、canonical term を提案する。

```md
You said "account". In this project that could mean User or Customer.
Recommended canonical term: Customer Account
Why: billing and login ownership are separate.
```

解決した project 固有用語は、domain doc 更新候補としてその場で出す。

```md
## Domain doc update candidate

Target: CONTEXT.md | CONTEXT-MAP.md context

**Customer Account**:
A billing-owned account that groups invoices and payment responsibility.
_Avoid_: account, user account
```

`CONTEXT.md` は glossary であり、実装手順、file path、task list を入れない。

### 5. Stress-test concrete scenarios

Domain relationship が曖昧な場合、具体シナリオで境界を確認する。

- edge case;
- ownership conflict;
- lifecycle transition;
- partial failure;
- existing code behaviorとの矛盾。

### 6. Capture resolved decisions

resolved decision は次のどれかに入れる。

- PRD / issue body の `Implementation Decisions`
- agent brief の `Human decisions already made`
- domain doc update candidate, if it is terminology
- proposed ADR, only if the ADR lifecycle criteria are met

未実装の planning decision を `accepted` ADR にしない。

## Output when done

```md
## Clarified Summary

### Goal

### Non-goals

### Resolved decisions

### Remaining assumptions

### Domain doc updates

### Human decisions still needed

### Recommended next skill

### Suggested brief or issue seed
```

## Stop conditions

止める条件:

- human-only decision が残っている;
- required context is inaccessible;
- user says to stop and summarize;
- the plan is now ready to pass to `agent-ready-issues` or `triage-brief`.

## Quality bar

Good clarification:

- reduces possible interpretations;
- creates reusable terms;
- explains why each decision matters;
- leaves implementation choices to the implementation agent where safe.

Bad clarification:

- asks questions answered in the repo;
- asks many questions at once;
- turns implementation details into premature commitments;
- writes unimplemented decisions as accepted architecture.
