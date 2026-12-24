# PBI Input

## Task

- task-id: TASK-works-autopublish-20261224-name-the-story-1min
- title: 「物語に題をつける1分」をWorksへ掲載
- owner: Codex site writer
- date: 2026-12-24

## Request Summary

- 依頼の要約: GLMの応答検証エラーを証拠に基づいて診断・解消し、承認済みの7点納品「物語に題をつける1分」を、下書きプレビュー、レビュー、CI、PR、Pages本番確認まで進める。
- 背景: ユーザーの「Coco毎日の修復ワーク」制作後サイト工程の継続承認と、今回の「GLMの応答検証エラーの原因を調べて解消し、作業を再開してサイト公開・本番確認まで最後まで実施してください。」という依頼。

## Goal

- 達成したいこと: `name-the-story-1min` を既存の公開レビュー `koufuku-ni-naritai-nara-koufuku-ni-narou-to-shite-wa-ikenai` に結び、1件だけ公開する。
- 完了条件: 納品7点のハッシュと画像寸法が一致し、読者向けの悩み・問い・見方・任意の一歩・研究限界が確認できる。レビュー、テスト、CI、squash merge、Pages、本番一覧・詳細・相互リンク・共有画像の検証が成立する。

## Scope

- 含める: GLM応答検証エラーの原因分類とレビュー入力の修正記録、新規Markdownと元PNGの追加、既存作品件数テストの名前・期待値だけ46→47へ更新、同taskのPlanGate/検証/完了記録、`inbox/daily/2026-12-24.md` の本件記録。
- 含めない: 別のwork、既存review/gallery、画像生成・編集、`inbox/work`の原本や制作jobの更新、SNSへの投稿、公開後の遡及変更。

## Constraints

- 既存運用との整合: `docs/works-publishing.md` に従い、最新origin/mainからの隔離worktreeで作業。dry-run成功後にimportし、`published:false` でプレビューする。公開時は対象記事の `published` だけをtrueにする。
- 納品確認: 改訂済みの承認package `inbox/work/2026-12-24_1548_name-the-story-1min` の7点をreader jobのdelivery.json SHA-256と照合する。site-work.jsonとPNGは照合用に `/private/tmp/coco-site-input-name-the-story-1min` へbyte一致で一時コピーし、dry-run・通常importには改訂packageのsite-work.jsonを絶対パスで指定する。
- PR状態: `origin/main` は `6cbe087` (#242) まで同期済み。#242はmerge済み。既知のopen PR #223は別作業。12/18のpractice-question作業には触れない。
- レビュー許可: 今回のPlanGate、原稿、検証記録、サイト差分は、秘密情報・個人情報を除外した範囲でClaude CLIとOpenCode/Z.aiへ送信する許可を確認済み。

## References

- 関連ドキュメント: `AGENTS.md`, `docs/parallel-dev-config.md`, `docs/works-publishing.md`, `docs/brand/reading-with-coco-brand-strategy.md`, `docs/brand/reading-with-coco-content-guidelines.md`, `docs/brand/reading-with-coco-ai-operations.md`
- 関連issue / PR: #242（最新main）、#223（別件open。変更対象外）

## Notes

- 領域固有メモ: 制作jobは読み取り専用。作業元mainのdirty差分には触れない。
- 未確定事項: なし。固定件数テストはorigin/mainの実数46件を確認済み。
