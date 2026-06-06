# Handoff Receipt Format

handoff は圧縮された文脈であり、現在の workspace truth ではない。

受け取り側 agent が誤解しないよう、Engineering Steward は handoff に receipt を付ける。

## Handoff template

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
- Confidence:

## Current goal

What the next agent should accomplish.

## Completed

- Completed item 1
- Completed item 2

## Decisions compressed into this handoff

- Decision:
  - Status: proposed | accepted | rejected | unknown
  - Evidence:

## Pending

- Pending item 1
- Pending item 2

## Must recheck live before acting

- git status / branch
- latest issue or project doc comments
- current test result
- generated artifact freshness
- access to required services

## Risks

- Risk:
  - Why it matters:
  - Mitigation:

## Suggested next skill

- Skill:
- Why:
```

## Receipt fields

**Last verified command**:
最後に実際に確認した command。なければ `Not verified` と書く。

**Last verified result**:
command の結果。成功/失敗/未実行を分ける。

**Confidence**:
`high` / `medium` / `low`。handoff の鮮度と検証度を表す。

**Must recheck live before acting**:
受け取り側が作業前に必ず再確認する項目。handoff が古くなっても事故を防ぐための欄。

## Rules

- handoff に secret、token、JWT、PAT、秘密鍵を書かない。
- 未確認の判断は `unknown` または `proposed` として扱う。
- 完了していない作業を完了済みにしない。
- 生成 artifact の path を書く場合、freshness check も書く。
- 次 agent に具体的な最初の一手を渡す。
