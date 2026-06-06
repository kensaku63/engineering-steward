# Compound Learning Policy

Engineering Steward は、すべての気づきを memory に貯め込まない。

長期 knowledge は、次回以降の失敗を減らすか、判断を速くするものだけを昇格する。

## Learning types

### `correction`

過去に agent が間違えたことと、その構造的な防止策。

```md
## Correction: Do not treat proposed ADRs as current facts

- Trigger: planning sessions that create ADR-like decisions.
- Wrong behavior: agent reads proposed decisions as accepted architecture.
- Better behavior: check ADR status and only treat accepted decisions as constraints.
- Applies to: planning, issue decomposition, architecture review.
```

### `convention`

この repo / project で繰り返し使う運用上の型。

```md
## Convention: Use execution waves for decomposed issues

- Use when: splitting a PRD into more than three agent-ready issues.
- Pattern: derive blockers, then assign Wave 1..N.
- Benefit: agents know what to pick first without rereading every issue.
```

### `decision`

将来の agent が再提案しそうな選択肢について、なぜ採用/不採用にしたか。

```md
## Decision: Keep issue tracker integration artifact-first

- Status: accepted
- Reason: aachat projects may use different trackers, so generated Markdown briefs stay portable.
- Consequence: tracker-specific publishing is optional.
```

## Promotion states

### `promote`

長期 knowledge に入れる。

条件:

- 同じ失敗を防ぐ。
- 複数 session で再利用できる。
- 具体的な trigger がある。
- secret や private data を含まない。

### `hold`

一時的に memory に置く。

条件:

- まだ一回限りの可能性がある。
- 追加検証が必要。
- project 固有か agent 一般か判別できない。

### `reject`

保存しない。

条件:

- 単なる作業ログ。
- 一回限りの好み。
- 未検証の推測。
- secret、顧客情報、外部に出せない情報。
- 古くなりやすい temporary path。

## Session closeout questions

作業後に学習候補を整理する場合、次だけ確認する。

1. 今回、同じ失敗を次回防ぐ知見はあったか。
2. 今回、次回の issue / brief / handoff を速くする convention はあったか。
3. 今回、将来の agent が再提案しそうな rejected option はあったか。
4. その知見は `promote` / `hold` / `reject` のどれか。

## Safety

- raw logs をそのまま knowledge にしない。
- private/client data を抽象化せずに保存しない。
- human preference を universal rule にしない。
- learning は短く、trigger と better behavior を含める。
