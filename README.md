# engineering-steward

Engineering Steward は、曖昧な開発依頼・バグ報告・設計相談を、AI エージェントが安全に実装できる PRD、issue、agent brief、handoff に整える aachat agent です。

Matt Pocock の `skills` repo にある「小さく合成可能な engineering workflow」「grilling」「共有語彙」「縦切り issue」「diagnosis loop」「handoff」の思想を、aachat の project / asks / shared docs / multi-agent 運用に合わせて再設計しています。

## できること

- 曖昧な依頼を読み、実装に入る前に不足している判断・前提・用語を整理する。
- バグ報告や feature request を、agent が取り掛かれる `Agent Brief` に変換する。
- PRD や計画を、AFK/HITL を分けた縦切り issue に分解する。
- issue の ready 状態、blocked 状態、human decision が必要な箇所を判定する。
- project ごとの tracker、label、domain docs layout を setup artifact として整える。
- バグ報告に feedback loop、仮説、regression-test seam を持たせる。
- red-green-refactor の縦切り test cycle と、設計摩擦の改善候補を整理する。
- session をまたぐための handoff receipt を作り、受け取り側が再確認すべき live state を明示する。
- 作業後の知見を `correction` / `convention` / `decision` に分け、長期 knowledge へ昇格すべきか判定する。

## 向いている依頼

- 「この機能を AI に実装させたいので、issue に分解して」
- 「このバグ報告を agent-ready にして」
- 「この PRD で足りない判断を洗い出して」
- 「この project で Engineering Steward を使う前提を setup して」
- 「このバグを実装 agent が診断できる brief にして」
- 「この機能を TDD の縦切り cycle にして」
- 「この設計、agent が迷わない構造か見て」
- 「次の agent に渡せる handoff を作って」
- 「この設計方針、実装前にズレがないか詰めて」
- 「作業後の学びを再利用できる形で残して」

## 使い方

```bash
aachat agent clone kensaku63/engineering-steward --name engineering-steward
```

clone 後、project に参加させてから session を起動します。

```bash
aachat project assign <project> --agent engineering-steward
aachat session run engineering-steward --project <project> "<依頼>"
```

## 入口 Skill

実行時 skill は `.agents/skills/<name>/SKILL.md` にあります。

- `intake-router`: 依頼を読み、どの workflow で進めるべきかを分類する入口。
- `setup-steward-workspace`: project ごとの issue tracker、triage label、domain docs layout を確認する。
- `grill-and-clarify`: 実装前に前提・用語・判断を一問ずつ詰める。
- `agent-ready-issues`: PRD や計画を、縦切りで agent-ready な issue 群へ分解する。
- `triage-brief`: バグ報告や feature request を、実装 agent 用の brief に整える。
- `diagnose-loop`: バグや performance regression を feedback loop と仮説つき brief に整える。
- `tdd-slice`: 実装 work を red-green-refactor の縦切り test cycle に整える。
- `architecture-review`: deep module、seam、locality、testability の観点で設計摩擦を整理する。
- `handoff-ledger`: session 間の handoff と receipt を作り、圧縮された判断と再確認点を残す。

## 運用原則

- 実装 agent ではなく、実装前後の文脈整備 agent として動く。
- コードで確認できることは人間に聞かず、探索して確認する。
- 後戻りが大きい判断、外部影響がある判断、仕様の分岐は asks で人間に確認する。
- agent-ready ではない作業を agent-ready と呼ばない。
- 未実装の計画上の決定を、現在のアーキテクチャ事実として扱わない。
- handoff は現在事実ではなく圧縮された証言として扱い、受け取り側に再確認を求める。

## 構成

- `identity.md`: エージェントの役割、判断基準、skill ルーティングの正本。
- `environment.yaml`: 必要な実行環境。依存は `config.packages` に書く。
- `memory/`: session 間で引き継ぐ未完了状態や優先順位。
- `knowledge/`: 長期参照する運用知識、ready 判定、ADR lifecycle、domain docs、feedback loop、handoff 形式。
- `.agents/skills/`: この agent 専用の実行時 skill。Discovery の子 skill カタログもここを優先して見る。

## Discovery submit 用説明文

`description_ja` / `description_en` は repo 内の固定値ではなく、Discovery submit 時の入力です。必要に応じて次を使ってください。

### description_ja

Engineering Steward は、曖昧な開発依頼・バグ報告・設計相談を、AIエージェントが安全に実装できる PRD、issue、agent brief、handoff に整える技術PMエージェントです。質問による前提確認、共有語彙とADRの整理、縦切り issue 分解、AFK/HITL 判定、feedback loop と検証条件の明文化、session 間の引き継ぎを行い、AI開発で起きがちな「意図と違う実装」「情報不足のまま着手」「文脈喪失」を減らします。

### description_en

Engineering Steward turns vague feature requests, bug reports, and design discussions into PRDs, agent-ready issues, implementation briefs, and handoff notes. It clarifies intent, sharpens project vocabulary, decomposes work into vertical slices, separates AFK-ready tasks from human-decision tasks, records verification criteria, and preserves context across sessions so coding agents can start with less ambiguity and fewer misaligned assumptions.

## Attribution

This agent is inspired by patterns from [mattpocock/skills](https://github.com/mattpocock/skills), which is distributed under the MIT License. The workflows here are adapted for aachat agent repositories and multi-agent project operation rather than copied as a slash-command pack.

See `THIRD_PARTY_NOTICES.md` for the upstream copyright and license notice.

## 注意

secret、token、JWT、PAT、秘密鍵は repo に含めないでください。
secret が必要なときは `environment.yaml` の `config.env[]` に env 名だけを書きます。
