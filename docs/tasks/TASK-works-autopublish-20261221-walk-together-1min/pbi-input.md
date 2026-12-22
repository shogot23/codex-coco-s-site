# PBI Input

## Task

- task-id: TASK-works-autopublish-20261221-walk-together-1min
- title: 「一緒に歩く道を考える1分」をサイトへ公開
- owner: Codex（single writer）
- date: 2026-12-21

## Request Summary

- 依頼の要約: 今回の「Coco毎日の修復ワーク」で新規制作に成功した1件を、既存のWorks機能へ取り込み、プレビュー、レビュー、PR、squash merge、Pages本番確認まで進める。
- 背景: 更新後の自動化設定に基づく今回の新規成果物であり、ユーザーは制作後のサイト自動公開を継続承認している。親タスクでPR・merge・Pages公開確認も明示されている。

## Goal

- 達成したいこと: 『世界一効率がいい 最高の運動』につながる「一緒に歩く道を考える1分」を、新規slug `walk-together-1min` のWorksページとして正しく公開する。
- 完了条件: 対象1件の一覧・詳細・画像・手順・出典・関連レビューを本番URLで確認し、指定の検証とレビューに合格してsquash mergeとPages deployを確認する。

## Scope

- 含める:
  - `src/content/works/walk-together-1min.md`
  - `src/assets/works/walk-together-1min.png`
  - `scripts/work-import.test.mjs` の固定件数テスト名・期待値45→46の同期のみ
  - `docs/tasks/TASK-works-autopublish-20261221-walk-together-1min/` のPlanGate、検証記録、完了状態、日次記録
  - `inbox/daily/2026-12-22.md` の当日分記録
- 含めない: 既存記事・既存画像、共通UI、既存の他テスト、制作原本、history、SNS投稿、元のdirty checkout。

## Constraints

- 既存運用との整合: 最新 `origin/main` のSHA `36ed01624c7c0dfc102d2bc6d73fc42fb461f06b` を基点に隔離し、`docs/works-publishing.md` とレビューゲートに従う。通常import時点では `published:false` を保ち、プレビュー後に対象記事だけ公開状態へ切り替える。
- 納期 / 優先度: 今回の定期実行内で完了。各テスト、プレビュー、レビュー、CI、deployの失敗時はそのゲートで停止する。
- 触ってよいファイルや領域: 上記の対象ファイルと、このPlanGate配下のみ。定期公開に必要な固定件数同期は、テスト名と期待値45→46の2行だけとする。

## References

- 関連ドキュメント: `AGENTS.md`, `docs/parallel-dev-core.md`, `docs/parallel-dev-config.md`, `docs/works-publishing.md`, `docs/brand/reading-with-coco-brand-strategy.md`, `docs/brand/reading-with-coco-content-guidelines.md`, `docs/brand/reading-with-coco-ai-operations.md`
- 関連 issue / PR: なし。起点は最新mainの `36ed01624c7c0dfc102d2bc6d73fc42fb461f06b`。

## Notes

- 領域固有メモ: 入力JSONのSHA-256は `44dedeeee35a06cfb00bc0e6dc81f5fce2e41088711e854b1954eac75907acf6`、隣接PNGは `612f25b624c3824a715d9ada2181daa6e69014ea388c1f9f2dc793000dbbf539`。PNGは1080×1350。参照レビューは公開済みで、書名は完全一致する。
- 未確定事項: CIの所要時間、Pages deployの実URL・配信画像内容は実行後に確認する。
