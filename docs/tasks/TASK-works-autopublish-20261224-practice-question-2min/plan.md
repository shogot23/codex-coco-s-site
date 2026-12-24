# Plan

## Task

- task-id: TASK-works-autopublish-20261224-practice-question-2min
- related pbi: `pbi-input.md`

## Intent

- 何を変えるか: 公開済みの関連レビューにつながる新規ワーク1件を、既存の取り込み手順で追加し、確認後に公開する。
- なぜ今やるか: ユーザーが12/24再制作版の公開確認まで継続承認している。
- visual thesis: 納品済み4:5画像を使い、夜まで残る自責、封筒の添付忘れ、ノートの問い、先に添付する / ここで終える二つの選択が順に読める構図を保つ。
- content plan: 仕事の小さなミスを一日全体へ広げてしまう悩みから始め、一件に問いを添える見方、研究課題と短縮ワークの違い、試す・休む・相談・終了の選択肢を案内する。
- interaction thesis: 一覧から詳細へ進み、2分の手順と出典を読み、関連レビューへ戻れる。実施者は次の工夫を試すか、休む・相談・終了を選べる。

## Scope Declaration

- 変更対象ファイル: `src/content/works/practice-question-2min.md`、`src/assets/works/practice-question-2min.png`、`scripts/work-import.test.mjs` の今回1件分の固定件数名・期待値、`docs/tasks/TASK-works-autopublish-20261224-practice-question-2min/` のPlanGate・検証・状態・daily記録。
- 変更しないもの: 本体checkoutの差分、旧納品、他ワーク、画像の再生成、ブランド・UI・公開ルール、SNS。

## Parallel Work Check

- [ ] P1: 同時に進めるべき独立タスクが2つ以上ある
- [ ] P2: 各タスクの対象（ファイル・調査範囲）が完全に分離されている
- [ ] P3: 順序に依存がない（どちらが先でも成立する）

依存順のある単独作業として進め、追加委任はしない。

## Implementation Steps

1. 新規隔離worktreeが `origin/main` 6cbe087と一致すること、12/24改訂納品7点のSHA・PNG寸法、既存slug / imageの不存在、公開レビューの書名・公開状態を確認する。
2. 12/24の `site-work.json` を使いdry-run、出力先・衝突なし・`published:false`を確認してから通常importする。PNGは納品原本とのSHA / `cmp` を確認する。
3. 初期下書きの原文・画像・desktop / mobile previewを確認する。悩み→一件と一日を分ける問い→小さな工夫・休む・相談・終了の余地、本人視点、出典、研究限界、安全案内を照合する。preview中はnoindex/nofollowを確認し、完了後に対象記事の `published` だけtrueへ変更する。
4. `npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist` を実行。変更前に固定件数期待値を再確認する。開始時のbase `6cbe087` は46件だったため、初回はテスト名と期待値を46→47へ更新した。PR作業中にPR #244がmainへ入り、最新base `abf6fb7` は47件になったため、今回分だけ47→48へ更新して全テストを再実行する。件数差の理由はstatusへ記録する。
5. 公開差分のClaude CLI (`glm-5.3`) / OpenCode (`zai-coding-plan/glm-5.4`) レビューを成立させ、実モデル・schema・対象hash・blocking 0を確認する。指摘は原文・テストと照合し、必要な最小修正後に再審査する。
6. 想定差分・レビュー・検証結果を確認してcommit / push / PR。CI成功・merge可能・レビュー成立を確認してsquash mergeする。
7. merge後はmain同期とbranch cleanupを行い、Pages runをmerge SHAと照合。productionのホーム上のワークCTA、一覧の対象ワーク、詳細・レビューとの相互リンク・共有画像・最適化画像を確認し、status / dailyを更新する。

## Risks And Guards

- 想定リスク: dirty本体checkoutとの衝突、旧版画像の誤取り込み、公開前のpublished変更、固定件数テスト、本人の経験・研究効果を過剰に推測した表現。
- 回避策: 最新originから新規隔離し、入力7点のSHAで版を固定する。dry-run / preview / 内容確認 / 両レビューと全検証後に対象1件だけ公開する。件数は確認したbase値に1を加える場合に限り、テスト名・期待値だけを更新する。開始時は46→47、PR #244反映後は47→48とする。
- scope 外に見つけた事項の扱い: 今回は変更せず記録する。

## Verification

- 実行するコマンド:
  - `npm run works:import -- <絶対site-work.json> --dry-run`
  - `npm run works:import -- <絶対site-work.json>`
  - `npm run test:works`
  - `npm run verify:frontend`
  - `npm run check:works-dist`
- 追加確認: 12/24版7点SHA、PNG寸法・byte一致、review / taxonomy / collision、desktop / mobile preview、published記事のindex可否、public HTML、480/1080画像、ホームのワークCTA、Pagesとproduction response。

## Approval

- approver: ユーザー継続承認 + Claude CLI / OpenCodeの独立レビュー
- status: approved (2026-12-24)
- note: Claude CLI / glm-5.3 と OpenCode / glm-5.4 の計画レビューを通過。blocking 0。preview後の公開フラグ変更から、全検証・両レビュー・merge・production反映までの順序で進める。個人情報・秘密情報はレビューへ送らない。

plan 承認前はコード変更しない。
