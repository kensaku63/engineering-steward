# ADR Lifecycle

ADR は「なぜそうしたか」を未来の agent に伝えるための文書であり、計画メモではない。

Engineering Steward は、未実装の計画決定を現在の architecture fact として扱わせないため、ADR の lifecycle を必ず区別する。

## Status

### `proposed`

計画中の決定。まだ実装・merge・運用反映されていない。

Consumer rule:

- 現在のコード事実として扱わない。
- PRD や issue の context としては参照してよい。
- 実装 agent には「計画上の決定」と明記して渡す。

### `accepted`

実装済み、または base branch / production / project standard に反映された決定。

Consumer rule:

- 現在の architecture constraint として扱う。
- contradict する変更案は、明示的な reopen / supersede を必要とする。

### `superseded`

後続 ADR に置き換えられた決定。

Consumer rule:

- 歴史的 context として読む。
- 現在の制約にはしない。

### `rejected`

検討したが採用しないと決めた選択肢。

Consumer rule:

- 同じ提案を繰り返さないための知識として読む。
- 状況が変わった場合のみ reopen を提案する。

## When to propose an ADR

次の 3 条件をすべて満たす場合だけ ADR を提案する。

1. 変更コストが高く、後から簡単に戻せない。
2. コードだけを見ると理由が分かりにくい。
3. 複数の合理的な選択肢の中から trade-off で選んだ。

## Planning decisions

実装前の planning session で生まれた決定は、原則として PRD の `Implementation Decisions` または issue body に置く。

ADR が必要な場合も、実装前は `status: proposed` にする。

```md
---
status: proposed
---

# Use event replay for import recovery

We plan to recover failed imports by replaying source events instead of mutating derived rows directly because...
```

## Promotion

`proposed` ADR を `accepted` に昇格する条件:

- 対応する実装が merge された。
- 検証が完了した。
- base branch の現在事実として扱ってよい。

昇格時は、対応 PR / issue / commit を追記してよい。

## Rejection or expiry

計画が中止された場合:

- decision が二度と提案されるべきでないなら `rejected` にする。
- 単に実施しなかっただけなら、PRD / issue 側に残し、ADR からは削除または archive する。

## Agent behavior

- `docs/adr/` を読むときは status を確認する。
- status がない ADR は、既存 repo では `accepted` 相当として扱う。ただし矛盾を見つけたら確認する。
- 新規 ADR では status を付ける。
- `proposed` を根拠に「現在こうなっている」と言わない。
