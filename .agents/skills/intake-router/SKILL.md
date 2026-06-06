---
name: intake-router
description: 開発依頼、バグ報告、設計相談、PRD、issue、handoff 依頼を読み、Engineering Steward のどの workflow で進めるべきかを分類する入口 skill。Use when a request starts, when intent is unclear, or when choosing between clarification, triage, issue decomposition, and handoff.
---

# Intake Router

依頼を受けたら最初に使う。目的は、すぐ実装することではなく、正しい workflow に入れること。

## 1. Classify

依頼を次のどれかに分類する。

| Request type | Route |
| --- | --- |
| 初回 setup / tracker・label・domain docs が不明 | `setup-steward-workspace` |
| 曖昧な feature / 設計相談 / 仕様確認 | `grill-and-clarify` |
| PRD / 計画 / 長文 spec を issue 化したい | `agent-ready-issues` |
| バグ報告 / 壊れている / regression | `triage-brief` or `diagnose-loop` |
| TDD / test-first / red-green-refactor の計画 | `tdd-slice` |
| architecture review / refactor direction / zoom out | `architecture-review` |
| 既存 issue を agent-ready にしたい | `triage-brief` |
| session を引き継ぎたい / 別 agent に渡したい | `handoff-ledger` |
| 作業後の学びを残したい | `handoff-ledger` then compound learning policy |

## 2. Gather obvious context

人間に聞く前に、利用可能な範囲で確認する。

- project shared docs
- setup artifacts under `docs/agents/` or project shared docs
- README / AGENTS / CLAUDE / CONTRIBUTING
- PRD / issue / handoff paths mentioned by the user
- CONTEXT / CONTEXT-MAP / ADRs
- `knowledge/issue-readiness-rubric.md`
- `knowledge/operating-principles.md`
- `knowledge/adr-lifecycle.md`
- `knowledge/steward-workspace-setup.md`

## 3. Decide the next action

出力は短く、次の形式にする。

```md
## Routing

- Request type:
- Recommended skill:
- Why:
- Immediate blocker:
- Next action:
```

## 4. Do not over-route

明らかに単一 workflow でよい場合、候補を複数並べない。

曖昧な場合だけ、上位 2-3 候補と違いを示して asks で確認する。

## 5. Stop conditions

次の場合は route だけ出して止める。

- user asked only for a recommendation;
- required artifact path is missing;
- work requires human decision before shaping;
- external publishing or destructive tracker updates are implied.
- tracker or label mapping is required but not configured.

## Examples

### Bug

User: 「ログイン後に 500 が出る。issue 化して」

Route:

- Request type: bug triage
- Recommended skill: `triage-brief`
- Why: symptom, expected behavior, repro, likely verification need to be separated before implementation.

### PRD decomposition

User: 「この PRD を agent が拾える issue に分解して」

Route:

- Request type: issue decomposition
- Recommended skill: `agent-ready-issues`
- Why: source material exists and needs vertical slices, blockers, waves, acceptance criteria.
