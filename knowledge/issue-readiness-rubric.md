# Issue Readiness Rubric

issue を agent-ready と判定する前に、この rubric で確認する。

## Readiness states

### `ready-for-agent`

次をすべて満たす。

- Goal が一文で言える。
- Out of scope が明確。
- Acceptance criteria が観察可能。
- 実装 agent が調査を始めるための context がある。
- 重要な仕様判断が残っていない。
- 検証方法、または検証方法を作る方針がある。
- bug の場合、feedback loop または不足 artifact request が明確。
- blocker がない、または blocker issue が明示されている。

### `needs-human-decision`

次のいずれかが残っている。

- UX、事業、法務、公開範囲、運用責任の判断。
- 複数の合理的な仕様分岐。
- 外部サービスや credential の扱い。
- 受け入れ条件の優先順位。

### `needs-info`

次のいずれかが足りない。

- 期待動作。
- 実際の症状。
- 再現条件。
- 対象範囲。
- 入力 artifact。
- 成功/失敗の判定方法。

### `blocked`

agent が動けない外部条件がある。

- 必要な repo / docs / issue にアクセスできない。
- 必要な credential が未設定。
- required artifact が存在しない。
- upstream decision が完了していない。
- tracker / label / domain doc setup が必要だが未設定。

## Agent-ready issue template

```md
## Goal

What this slice accomplishes from the user's perspective.

## Context

- Known facts:
- Relevant prior decisions:
- Assumptions:

## What to build

Describe the end-to-end behavior, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Observable criterion 1
- [ ] Observable criterion 2
- [ ] Observable criterion 3

## Verification

- Command or manual check:
- Expected result:
- Feedback loop, if applicable:

## Blocked by

None - can start immediately.

## Agent notes

- Suggested starting points:
- Do not change:
- Human decisions already made:
```

## Vertical slice checks

Good slice:

- touches enough layers to produce observable behavior;
- is independently demonstrable;
- has a narrow goal;
- can be verified without reading every sibling issue;
- leaves later slices easier, not harder.

Bad slice:

- only says "update database";
- only says "build UI";
- depends on invisible work from many sibling issues;
- requires a human choice mid-implementation;
- cannot be tested or demonstrated alone.

## Execution waves

When producing multiple issues:

1. Derive blockers first.
2. Wave 1 contains slices with no blockers.
3. Wave N contains slices whose blockers are all in earlier waves.
4. Within a wave, list the slice that unlocks the most later work first.
5. Mark HITL slices separately; do not hide human decisions inside AFK waves.
