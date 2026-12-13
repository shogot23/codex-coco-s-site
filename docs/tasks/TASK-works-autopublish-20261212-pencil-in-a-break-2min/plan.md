# Plan

## Task

- task-id: TASK-works-autopublish-20261212-pencil-in-a-break-2min
- related pbi: `pbi-input.md`

## Intent

- 何を変えるか: 既存のワーク記事形式を使い、新規ワーク1件と納品画像を非公開状態で追加してから公開する。
- なぜ今やるか: ユーザーが新規制作分のサイト掲載と公開確認まで続行するよう指示した。

## Scope Declaration

- 変更対象ファイル:
  - `src/content/works/pencil-in-a-break-2min.md`
  - `src/assets/works/pencil-in-a-break-2min.png`
  - `docs/tasks/TASK-works-autopublish-20261212-pencil-in-a-break-2min/*`
  - 固定件数テストは、実importの失敗が件数期待値だけの場合に限り、条件成立時はユーザーの条件付き承認範囲で、2行を41から42へ変更して再レビューする。
- 変更しないもの: 共通UI、他のワーク、レビュー記事、納品原本、SNS、元のdirty checkout、無関係なテスト・設定。

## Visual / Content / Interaction Thesis

- visual thesis: 既存ワーク詳細の組版と納品済み4:5画像を使い、予定表に休む枠を仮置きする情景をそのまま伝える。
- content plan: 用事が増えて休みが後ろへずれる困りごとから、本の問い、読者が選べる休息・相談・終了へつなぐ。
- interaction thesis: 一覧からワーク詳細へ進み、手順と既存書評を往復できる。新しいUI挙動は加えない。

## Parallel Work Check

- [ ] P1: 同時に進めるべき独立タスクが2つ以上ある
- [ ] P2: 各タスクの対象（ファイル・調査範囲）が完全に分離されている
- [ ] P3: 順序に依存がない（どちらが先でも成立する）

単一writerで実施する。

## Implementation Steps

1. PlanGate承認前はコードを変更しない。必要な承認後、site-work.jsonをdry-runし、通常importして `published:false` を確認する。
2. PC・mobile viewportのプレビューで一覧、詳細、画像、手順、研究限界、出典、書評リンクを確認する。本文と一覧・反省・一歩の流れを読者向け基準に照らす。
3. プレビュー通過後に対象Markdownの `published` だけtrueにし、必要な承認済み件数修正を含むレビューと全検証を行う。
4. ClaudeとOpenCode GLM-5.4の現行ゲート、差分審査、commit前・PR前・merge前確認を完了後、PR/CI/merge/Pagesを実施する。
5. 本番一覧・詳細・書評相互リンク・共有画像・HTML参照画像を確認し、statusと日次記録を更新する。

## Risks And Guards

- 想定リスク: slug・関連書評・画像の衝突、本文と画像/出典の不一致、固定件数テスト、GLM送信許可不足、既存PRとの競合。
- 回避策: 先にdry-run、`published:false` のpreview、scope確認。テスト失敗は原因を切り分け、範囲拡張前に親へ報告する。レビュー資料はハッシュを固定して送信許可を受ける。既存PRや別branchを変更しない。
- scope外に見つけた事項の扱い: 変更せずstatusに記録し、親へ報告する。

## Verification

- 実行するコマンド:
  - `npm run works:import -- <絶対site-work.json> --dry-run`
  - `npm run works:import -- <絶対site-work.json>`
  - `npm run test:works`
  - `npm run verify:frontend`
  - `npm run check:works-dist`
- 追加確認:
  - `npm run works:preview` でPCとmobile viewportを確認し、previewはローカル・noindexであることを確認する。
  - PR後に対象head、ラベル `codex` / `codex-automation`、CIを確認する。
  - Pages成功後に公開一覧、詳細、書評への往復リンク、OG画像、HTML参照WebPの実配信バイトを確認する。

## Approval

- approver: ユーザー（明示された継続依頼。scope と条件付きテスト修正は親が確認）
- status: approved
- note: 2026-12-13、ユーザーが親の承認範囲確認に対し最終実施を明示。外部レビューは計画3点・今回の公開本文/検証結果・条件付き固定件数2行差分に限定し、画像と他成果物は送信しない。Claude CLIのZ.AI GLM-5.3とOpenCodeのZ.AI Coding Plan GLM-5.4を宛先として許可。
