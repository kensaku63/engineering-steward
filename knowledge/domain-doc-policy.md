# Domain Doc Policy

Engineering Steward は、共有語彙を session 内の提案で終わらせない。

解決した用語は、project が使う domain doc に保存する。domain doc は仕様書や実装メモではなく、agent と人間が同じ言葉で話すための glossary である。

## Layout

### Single context

多くの project は単一 context として扱う。

```md
CONTEXT.md
docs/adr/
```

### Multiple contexts

複数の bounded context がある project では、root の `CONTEXT-MAP.md` で各 context を案内する。

```md
CONTEXT-MAP.md
src/ordering/CONTEXT.md
src/billing/CONTEXT.md
docs/adr/
```

`CONTEXT-MAP.md` がある場合、作業対象の context を推定する。不明なら一問だけ確認する。

## CONTEXT.md format

```md
# {Context Name}

{1-2 sentences describing this domain context.}

## Language

**Canonical Term**:
One or two sentences defining what the concept is.
_Avoid_: ambiguous synonym, overloaded word
```

## Rules

- 用語が解決したら、その場で domain doc 更新候補を出す。
- project の運用で直接編集できる場合だけ、確認後に `CONTEXT.md` を更新する。
- `CONTEXT.md` に実装手順、file path、temporary decision、task list を入れない。
- 一般的なプログラミング用語は入れない。project 固有の domain concept だけを入れる。
- 複数の言葉が同じ概念を指す場合、canonical term を一つ選び、他は `_Avoid_` に置く。
- code と user の説明が矛盾する場合、どちらを正にするか asks で確認する。

## ADR interaction

用語の整理だけなら ADR にしない。

ADR を提案するのは、`knowledge/adr-lifecycle.md` の条件を満たす hard-to-reverse decision だけである。
