# Steward Workspace Setup

Engineering Steward の skill は、project ごとに異なる issue tracker、label、domain doc layout を前提にしない。

初回利用時、または context が足りないと判断したときは、project 用の setup artifact を作る。

## Required setup artifacts

推奨保存先は project shared docs または repo の `docs/agents/`。

```md
docs/agents/issue-tracker.md
docs/agents/triage-labels.md
docs/agents/domain.md
```

### `issue-tracker.md`

- work item がどこにあるか: GitHub Issues、GitLab Issues、Linear、aachat docs、local markdown、other
- read / write / publish に使う command または人間 workflow
- external tracker 更新前に approval が必要か

### `triage-labels.md`

Canonical state と実際の label / field 値の対応を書く。

- `needs-triage`
- `needs-info`
- `ready-for-agent`
- `ready-for-human`
- `wontfix`

aachat 固有の補助状態として `blocked` と `needs-human-decision` を使ってよい。ただし tracker に publish するときは canonical state へ map する。

### `domain.md`

- `CONTEXT.md` / `CONTEXT-MAP.md` の場所
- ADR directory
- single-context か multi-context か
- domain doc を agent が直接更新してよいか、draft のみか

## Consumer rules

- setup artifact がある場合、各 skill は最初に読む。
- setup artifact がない場合、推測で tracker や label を作らない。
- external tracker に publish する前に、対象 tracker と label mapping を確認する。
- project の既存 `AGENTS.md` / `CLAUDE.md` に agent skill section がある場合、それを優先する。
