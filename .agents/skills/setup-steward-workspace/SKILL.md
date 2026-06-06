---
name: setup-steward-workspace
description: Engineering Steward が project ごとの issue tracker、triage label、domain docs layout を確認し、setup artifact を作る skill。Use when first using Engineering Steward in a project, when tracker/label/domain-doc context is missing, or before publishing issues/triage notes.
---

# Setup Steward Workspace

Engineering Steward の他 skill が迷わないよう、project 固有の運用情報を先に揃える。

## References

- `knowledge/steward-workspace-setup.md`
- `knowledge/domain-doc-policy.md`
- existing `AGENTS.md` / `CLAUDE.md`
- existing project shared docs

## Process

### 1. Explore current state

Read what already exists:

- issue tracker references in project docs;
- current labels / statuses if accessible;
- `CONTEXT.md` / `CONTEXT-MAP.md`;
- ADR directories;
- existing `docs/agents/`;
- aachat shared docs that describe work tracking.

Do not create duplicate setup docs if usable ones already exist.

### 2. Ask one setup question at a time

Resolve these decisions:

1. Issue tracker: where work items live and how publishing works.
2. Triage labels: mapping from canonical state to project labels.
3. Domain docs: single-context or multi-context, and whether agent may edit docs directly.

Recommend defaults from observed repo/project state.

### 3. Draft artifacts

Draft:

```md
docs/agents/issue-tracker.md
docs/agents/triage-labels.md
docs/agents/domain.md
```

If this is an aachat-only project without repo docs, draft equivalent shared docs instead.

### 4. Confirm before writing

Show the draft and ask for approval before editing files or shared docs.

Do not publish labels, create tracker fields, or modify external tools unless explicitly requested.

## Done output

```md
## Steward Setup

- Issue tracker:
- Triage labels:
- Domain docs:
- Artifacts written:
- Skills now unblocked:
```
