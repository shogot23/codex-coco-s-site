# PBI Input

## Task

- task-id: TASK-works-autopublish-20261216-future-work-words-2min
- title: 「未来のひと言から選ぶ2分」をサイト公開する
- owner: gpt-6-luna
- date: 2026-12-16

## Request Summary

- 依頼の要約: 制作・検証が完了した新規ワーク1件を、隔離 worktree でサイトへ取り込み、プレビュー、レビュー、PR、squash merge、Pages の本番表示確認まで行う。
- 背景: 定期制作の自動公開手順に基づき、全制作条件を通過した今回の成果物だけを公開する。

## Goal

- 達成したいこと: 『リスキリング超入門』に結びつく「未来のひと言から選ぶ2分」を、既存サイトの表示・書評導線と整合させて公開する。
- 完了条件: 下書きプレビューと全検証が成功し、Claude GLM-5.3 と OpenCode GLM-5.4 のレビューに未解決 blocking がなく、PR が squash merge され、Pages の一覧・詳細・書評リンク・共有画像を公開 URL で確認できる。

## Scope

- 含める:
  - `inbox/work/2026-12-16_2230_future-work-words-2min/site-work.json` に対応する新規 slug `future-work-words-2min` の Markdown と PNG 1件。
  - `scripts/work-import.test.mjs` の固定期待件数を44から45へ変更する。テスト名と期待値の2行に限定し、既存の全記事検査を維持する。
  - この作業の PlanGate、完了 status、2026-12-16 の daily 記録。
- 含めない:
  - 元の作業ツリー、既存ワーク、書評、ギャラリー、制作履歴の変更。
  - 画像の再生成・修正、2件目以降のワーク、テストの緩和や他の件数変更。
  - X / Instagram への投稿、SNS 用コピーの変更。

## Constraints

- 既存運用との整合: `docs/works-publishing.md` に従い、取り込み直後は `published: false` とし、確認完了後に対象1件だけを公開する。本文に構造化フィールドを重複させない。
- 納期 / 優先度: 今回の定期制作内で、公開確認まで完了する。
- 触ってよいファイルや領域: 隔離 worktree 内の新規タスク記録、`src/content/works/future-work-words-2min.md`、`src/assets/works/future-work-words-2min.png`、固定件数を示すテスト2行のみ。

## References

- 関連ドキュメント: `AGENTS.md`、`docs/parallel-dev-config.md`、`docs/works-publishing.md`、`docs/brand/reading-with-coco-brand-strategy.md`、`docs/brand/reading-with-coco-content-guidelines.md`、`docs/brand/reading-with-coco-ai-operations.md`、`docs/process/lightweight-plangate.md`。
- 関連 issue / PR: なし。ベースは最新 `origin/main`。

## Notes

- 領域固有メモ: 対象は `published: true` の書評 `risukiringu-cho-nyumon`。既存ページは `bookConnection`、`question`、`evidenceNote`、`safetyNote` を本文と別に表示する。
- 未確定事項: GitHub Actions と Pages の完了時刻は実行後に確認する。
- 承認根拠: ユーザーは今回の制作・掲載に限り、個人情報・秘密情報を除いた対象資料の Claude GLM-5.3 / OpenCode GLM-5.4 へのレビュー送信を許可し、サイト公開確認までの実行を指示した。公開工程は制作全条件成功時だけ継続する定期依頼の承認範囲内。
