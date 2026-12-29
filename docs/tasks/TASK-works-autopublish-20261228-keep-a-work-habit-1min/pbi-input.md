# PBI Input

## Task

- task-id: TASK-works-autopublish-20261228-keep-a-work-habit-1min
- title: 『列』「続けたい工夫を選ぶ1分」をサイト公開する
- owner: Codex site-stage single writer
- date: 2026-12-28

## Request Summary

- 依頼の要約: 制作完了した新作 `keep-a-work-habit-1min` を、隔離 worktree で preview と公開審査に通し、PR・CI・squash merge・Pages・本番表示確認まで行う。
- 背景: ユーザーは今回の「列」の原稿、画像プロンプト、サイト用JSON、検証資料、公開用差分を、秘密・個人情報を除外して審査目的でZ.aiへ送ることを許可した。`docs/works-publishing.md` の定期制作に対する継続承認も今回の新作に適用される。
- 対象入力: `inbox/work/2026-12-28_2232_keep-a-work-habit-1min/site-work.json` と同梱7点。開始時に7点すべて指定 SHA-256 と一致した。

## Goal

- 達成したいこと: 提供済み PNG とサイト原稿を既存の works schema に取り込み、下書き preview を確認してから新作1件だけ公開する。
- 完了条件: 読者向け文面と画像、desktop/mobile preview、全ローカル gate、Claude glm-5.3 と OpenCode GLM-5.4 の各必須レビュー、commit・push・PR・CI・merge前審査、squash merge、Pages deploy、本番の一覧・詳細・書評相互リンク・共有画像と最適化画像の実表示が確認済み。

## Scope

- 含める:
  - `src/content/works/keep-a-work-habit-1min.md` と `src/assets/works/keep-a-work-habit-1min.png` を新規追加。
  - `scripts/work-import.test.mjs` の作品数固定値とテスト名のみを50から51へ更新する。最新origin/mainで50件と確認済みで、本作を追加すると検査対象は51件になる。
  - この PlanGate、入力同一性の記録、status、`daily-2026-12-29.md`、最小限のレビュー・公開検証記録。
- 含めない: inbox制作ジョブ・原本7点・元のdirty worktreeの編集、既存作品・書評の編集、画像の生成や修正、SNS投稿、共有設定・UI・他テストの変更。

## Constraints

- 既存運用との整合: `docs/works-publishing.md`、`docs/parallel-dev-config.md`、ブランド指針に従う。最新 `origin/main` の隔離 worktree だけで変更し、`published:true` は preview 合格後に対象作だけ設定する。
- 触ってよい領域: 上記の新作2ファイル、指定した固定件数テスト2箇所、この task directory の記録。
- 審査送信: ユーザー許可範囲内で、秘密・個人情報を含めない対象資料のみ送信する。制作・画像生成ジョブの非公開情報や関係ないファイルは送らない。
- 失敗時: slug/画像衝突、preview、レビュー、検査、CI、deploy の失敗時はその gate で停止し、scope を増やさない。

## References

- `docs/works-publishing.md`
- `docs/parallel-dev-core.md`, `docs/parallel-dev-config.md`
- `docs/brand/reading-with-coco-brand-strategy.md`, `docs/brand/reading-with-coco-content-guidelines.md`, `docs/brand/reading-with-coco-ai-operations.md`
- `src/content/reviews/retsu.md`
- Base: `origin/main` `9d7a729f24618f313fbaef258f995eddf9f0dd3d`。`phone-at-dinner-1min` を含む最新mainから新しい隔離branchを作り、同じ7点から取り込む。前回の隔離差分は別worktreeに保全し、今回の検査・レビュー結果には流用しない。

## Notes

- 書評の問いは本人の公開文 retsu 41・50・65〜69行を参照し、昇進・会議は仮想例として記す。研究は大学生の成績提示と自己評価を扱い、職場の工夫選択やこの短縮ワークの効果を示さない。
- 7点のSHA-256を再確認し全件一致。`site-work.json` の `published:false`、relatedReview/title一致、最新mainにslug・画像の衝突がないことを作業開始時に確認した。作品数は50件で、本作追加後は51件を検査する。
