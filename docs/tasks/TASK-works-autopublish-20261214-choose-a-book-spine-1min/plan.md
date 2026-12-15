# Plan

## Task

- task-id: TASK-works-autopublish-20261214-choose-a-book-spine-1min
- related pbi: `pbi-input.md`

## Intent

- 何を変えるか: 既存のワークページ形式を使い、新規1件と納品画像を下書きとして取り込む。プレビュー確認後、対象記事だけを公開する。
- なぜ今やるか: ユーザーが今回新規制作した成果物のサイト掲載と、本番公開確認まで継続するよう承認している。

## Scope Declaration

- 変更対象ファイル:
  - `src/content/works/choose-a-book-spine-1min.md`
  - `src/assets/works/choose-a-book-spine-1min.png`
  - `docs/tasks/TASK-works-autopublish-20261214-choose-a-book-spine-1min/*`
- 変更しないもの: 共通UI、既存の書評・ワーク、他の納品物、制作原本、SNS、元のdirty checkout、固定件数テストや無関係な設定。

## Visual / Content / Interaction Thesis

- visual thesis: 既存のワーク詳細レイアウトと4:5の納品画像を使い、本棚とココちゃんの情景から「背表紙の言葉を選ぶ」動作へ視線が進むようにする。
- content plan: 未読本への負い目を入口に、本で得た「関心の地図」という見方を添え、二冊の背表紙を見る3手順と、休む・相談する・ここで終える選択肢を示す。研究で測った内容と短縮ワークの違いも残す。
- interaction thesis: 一覧から詳細を開き、手順と出典を読み、関連書評へ往復できる既存導線を使う。新しいUI挙動は加えない。

## Parallel Work Check

- [ ] P1: 同時に進めるべき独立タスクが2つ以上ある
- [ ] P2: 各タスクの対象（ファイル・調査範囲）が完全に分離されている
- [ ] P3: 順序に依存がない（どちらが先でも成立する）

制作物の統合・サイト変更・検証を一人の単一writerが順番に行う。

## Implementation Steps

1. PlanGateを固定する。納品7点のハッシュ、既存slug・画像・レビューとの衝突、分類ID、書誌、出典、本人の視点と「悩み→見方の余地→選べる一歩」を再確認する。
2. `works:import --dry-run` が成功した場合のみ通常importし、Markdownの `published:false` とPNGのSHAを確認する。
3. `works:preview` をデスクトップとモバイルのviewportで確認する。一覧・詳細・画像・手順・出典・書評へのリンク、noindex、本文の4点チェックに問題がない場合だけ対象Markdownの `published` をtrueへ変更する。
4. `npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist` と差分確認を行う。失敗時は次工程へ進まない。固定件数失敗も自動で直さず停止する。
5. 承認済みの限定資料と差分をClaude GLM-5.3、OpenCode GLM-5.4に審査送信する。blockingが0であることを確認してcommit・push・PRへ進み、CI成功・差分・merge可能状態・merge前レビューを確認後squash mergeする。
6. 最新mainを隔離worktree側で同期し、安全にbranchを片付ける。Pages成功後、公開一覧・詳細・書評相互リンク・共有画像・HTML参照の最適化画像を実URLで確認する。statusと日次記録を更新する。

## Risks And Guards

- 想定リスク: slug・画像・関連書評の衝突、分類・書誌・出典の誤り、公開文の視点や研究範囲の逸脱、preview/CI/Pagesの失敗。
- 回避策: dry-runと下書きpreviewで段階確認し、manifestのSHAと公開先を照合する。本文は本人が書き手として話す。翻案と研究介入、未検証の短縮ワークを区別する。いずれかのゲート失敗時は公開へ進まない。
- scope外に見つけた事項の扱い: 変更せず、statusに記録して親へ報告する。

## Verification

- 実行するコマンド:
  - `npm run works:import -- <local path> --dry-run`
  - `npm run works:import -- <local path>`
  - `npm run test:works`
  - `npm run verify:frontend`
  - `npm run check:works-dist`
  - `git diff --check`
- 追加確認: previewではPC・モバイル双方の一覧・詳細・画像・手順・出典・本への往復リンクとnoindexを確認。PR後はCI、merge後はPagesのdeploy状態と実URLを確認する。

## Approval

- approver: ユーザー
- status: approved
- note: ユーザーは自動化の更新後にこの回で新規制作した1件の取り込みから、PR、CI合格時のsquash merge、Pages公開確認まで継続して実施するよう「では実施してください」と指示した。今回の2レビューへの送信も明示許可済み。送信先・対象・除外は `pbi-input.md` の範囲に固定し、これを本PlanGateの承認根拠とする。

## Execution Order Note

- 2026-12-14: 隔離worktreeに依存が無かったため、最初のdry-runは `sharp` の解決に失敗した。lockfileどおりに依存を導入して同じdry-runが成功し、その後、計画レビューに先立って通常importを実行した。追加されたのは対象MarkdownとPNGの2点で、Markdownは `published:false`。PlanGateの範囲・承認は固定済みで、プレビューや公開状態への変更には進まず、ここで計画をレビューする。依存不足以外のimportエラーは無い。
