# PBI Input

## Task

- task-id: TASK-works-autopublish-20261224-practice-question-2min
- title: 「出来事に問いを添える2分」を12/24改訂版でサイト掲載
- owner: Codex Luna
- date: 2026-12-24

## Request Summary

- 依頼の要約: 12/24に再制作・検証済みの同ワーク最新版を1件だけサイトに掲載し、PR・squash merge・Pages・本番表示まで確認する。
- 背景: ユーザーは今回の計画・原稿・検証・差分から個人情報と秘密情報を除いたClaude CLI / OpenCode経由のZ.ai審査、サイト公開までの継続作業を許可している。今回の入力は12/24改訂納品へ完全に切り替える。

## Goal

- 達成したいこと: `practice-question-2min` を『人生が変わる最強の習慣』の公開済みレビューに関連付け、仕事の小さなミスを夜まで引きずる自責に対して、出来事と一日を切り分ける余地を示す。
- 完了条件: 12/24納品7点と画像を照合し、本文・一覧・導線・公開出力を確認。両レビュー、全検証、CIを通し、squash merge・Pages成功・本番の一覧、詳細、相互リンク、共有画像を確認する。

## Scope

- 含める: `practice-question-2min` のMarkdown / PNG、今回分PlanGate・検証記録、固定件数テスト名と期待値だけの1件増分。作業開始時のbaseでは46→47、PR #244反映後の最新baseでは47→48。
- 含めない: 12/18・12/21旧納品の取り込み、SNS投稿、既存ワークの遡及公開、画像生成・差し替え、無関係なテストや本文の変更、本体checkoutの編集。

## Constraints

- 既存運用との整合: `docs/works-publishing.md`、`docs/parallel-dev-config.md`、ブランド3文書、`glm-review`、`pr-merge` に従う。開始時に `origin/main` 6cbe087から作った新規隔離worktreeを使い、PR作業中にPR #244でmainが更新された後は最新baseを統合して件数を再確認する。
- 納期 / 優先度: 今回の実行内で本番確認まで進める。
- 触ってよいファイルや領域: `src/content/works/practice-question-2min.md`、`src/assets/works/practice-question-2min.png`、`scripts/work-import.test.mjs` の固定件数テスト名と期待値のみ、本PlanGate配下の記録のみ。

## References

- 関連ドキュメント: `docs/works-publishing.md`、`docs/parallel-dev-config.md`、`docs/brand/reading-with-coco-brand-strategy.md`、`docs/brand/reading-with-coco-content-guidelines.md`、`docs/brand/reading-with-coco-ai-operations.md`
- 関連 issue / PR: 公開済みレビュー `jinsei-ga-kawaru-saikyo-no-shukan`。基点は `origin/main` 6cbe0872af0444cd87087da366d98142e6ea34cc。

## Notes

- 領域固有メモ: 12/24改訂納品のみを入力にする。`site-work.json` SHA-256 `bf46d29e77d646837a47f5a9c86dfbbae1cf39a81394782f3a429f7545d8d09b`、PNG SHA-256 `6d7be07c00beb20b831b41bc84bcb9ff992f1cbb48f1d4c8a280fa360392446e`。7点はdelivery.jsonと一致し、PNGは1080×1350。初期公開状態はfalse。
- 未確定事項: import / preview / tests / build / CI / Pagesの結果は実行後に記録する。
