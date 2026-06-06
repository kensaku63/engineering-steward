---
name: triage-brief
description: バグ報告、feature request、未整理 issue を読み、再現状況・既知事実・不足情報・検証方法を分けた agent brief に変換する skill。Use when triaging issues, preparing bugs for agents, or deciding whether work is ready-for-agent, needs-info, needs-human-decision, or blocked.
---

# Triage Brief

未整理の依頼を、実装 agent が安全に扱える brief にする。

## References

- `knowledge/issue-readiness-rubric.md`
- `knowledge/operating-principles.md`
- `knowledge/adr-lifecycle.md`
- `knowledge/steward-workspace-setup.md`
- `knowledge/out-of-scope-policy.md`
- `knowledge/feedback-loop-policy.md`

## Process

### 1. Gather context

Read:

- full issue / request body;
- comments and prior triage notes;
- linked PRD / docs / screenshots / logs;
- relevant project docs;
- setup artifacts and triage label mapping, if tracker updates are requested;
- out-of-scope records for enhancement requests;
- relevant code or tests if accessible.

Do not re-ask questions already answered in prior comments.

### 2. Classify

Pick one category:

- `bug`
- `enhancement`
- `maintenance`
- `question`

Pick one readiness state:

- `ready-for-agent`
- `needs-info`
- `needs-human-decision`
- `ready-for-human`
- `blocked`
- `wontfix-candidate`

Explain why.

### 3. Bugs: attempt reproduction or define missing repro

For bugs, prefer an agent-runnable feedback loop.

Try, in order when practical:

1. existing failing test;
2. minimal test;
3. command / CLI repro;
4. HTTP request / curl;
5. headless browser script;
6. fixture replay;
7. precise missing-info request.

If reproduction is not possible, say exactly what is missing.

For difficult bugs or performance regressions, route to `diagnose-loop` and include ranked hypotheses before recommending implementation.

### 4. Enhancements: check out-of-scope records

For enhancement requests, check prior out-of-scope decisions before recommending implementation.

If a match exists, surface it and ask whether to keep the prior rejection or reconsider.

Only mark `wontfix-candidate` when the request conflicts with documented scope, an accepted ADR, or a durable out-of-scope decision.

### 5. Produce Agent Brief

```md
## Agent Brief

### Category

bug | enhancement | maintenance | question

### Readiness

ready-for-agent | needs-info | needs-human-decision | ready-for-human | blocked | wontfix-candidate

### Goal

### Current evidence

- Reporter says:
- Observed in code/docs:
- Prior decisions:

### Reproduction status

- Status: reproduced | not reproduced | not attempted | insufficient info
- Steps or attempted command:
- Result:

### Prior out-of-scope check

- Match: none | {record}
- Decision needed:

### Expected behavior

### Actual behavior

### Scope and non-scope

### Suggested starting points

### Acceptance criteria

- [ ] ...
- [ ] ...

### Verification

- Command or check:
- Expected result:

### Questions for human

- Only specific actionable questions.

### Notes for implementation agent

- Assumptions:
- Do not change:
- Risk:
```

## Needs-info template

Use specific questions only.

```md
## Needs Info

We can prepare this for an implementation agent once the following are answered:

1. What exact input/action triggers the issue?
2. What did you expect to happen?
3. What happened instead? Include error text or screenshot if available.
4. Does it reproduce consistently or intermittently?
```

## Wontfix candidate

Only mark `wontfix-candidate` when the request conflicts with documented scope, an accepted ADR, or an explicit product constraint.

When rejecting an enhancement, preserve the reasoning in an out-of-scope record if future agents are likely to re-suggest it.

## Quality bar

A good triage brief lets a fresh implementation agent start without reading the entire discussion, while still naming what must be checked live.
