# Status

- task-id: TASK-works-autopublish-20261214-choose-a-book-spine-1min
- state: ローカル公開ビルドと検証成功。最終レビュー、PR、CI、merge、Pages、本番確認へ進む。
- updated: 2026-12-15 JST
- branch: `codex/publish-choose-a-book-spine-1min`
- base: `origin/main` `66d0eba192e98c3b0bde174a01cce532dd80d923`

## 対象と承認

- 対象は「背表紙を選ぶ1分」、永田希『積読こそが完全な読書術である』、関連レビュー `tsundoku-dokushojutsu` の1件。納品7点のSHA-256がdelivery.jsonと一致。PNGは1080×1350、SHA-256は `f6b1fc68f6433174db50b61afbd996ee41693ba49a228131af67261874ec9df3`。
- ユーザーはこの新規1件の取り込みからCI合格時のsquash merge、Pages公開確認までを承認。公開予定原稿、出典、画像文字起こし、検証結果、掲載計画と差分の両レビュー送信を許可。画像本体、正本、個人情報、既存作業は送信対象外。
- 追加で「最後までやりきってください」と継続を指示。固定件数だけが失敗した場合のテスト名と期待値の2行を43から44へ更新することも「2行の更新を許可して公開まで続行」と承認した。
- 元checkoutの既存差分を保持し、隔離worktreeで作業。slug・画像衝突なし。関連レビューの書誌、公開状態、分類、出典、本人の文章を照合した。

## 経過と検証

- `sharp` 不足で初回dry-runが停止。lockfileどおり依存を導入後、dry-runと通常import成功。下書きの `published:false` と納品PNGとのbyte一致を確認。
- PlanGate 3点は初回OpenCode 300秒timeout、600秒再試行はschema/target不一致で停止。継続指示後、元の3点と対象hash `3c2fe7a147234f16e25159e89ecff5717cade81fd295e5206f8fd6a7c0ef5b88` を維持して再開。Claude実モデル `glm-5.3` のarch/diff、OpenCode実モデル `zai-coding-plan/glm-5.4` のPlanGateレビューが成立し、blocking 0。参考指摘は原文と検証で照合した。
- PC 1440×1080、モバイル393×852のpreviewで一覧、詳細、画像、3手順、出典、書評との往復、noindex/nofollow、横はみ出しなしを確認。書評画像の派生物は標準のmedia生成後に再確認し、双方で読み込み成功。対象Markdownの `published` だけをtrueへ変更した。
- `npm run test:works` は新規追加による43→44の固定件数だけが失敗。承認済みの2行を更新し、再実行で35/35成功。全44件の本文検査を維持した。
- `npm run verify:frontend`: lint、typecheck、build、E2E成功（157 passed、7 skipped）。`npm run check:works-dist` 成功。公開出力のHTMLと480/1080画像を確認する検査が通過した。
- 出典は筑摩書房の書誌・紹介、本人書評、Bainsほか PMID 40823901。研究は抜粋後の楽しさ等を比較。背表紙を見る1分版と負い目への効果は未検証。書籍全文は未確認。困りごとから関心をたどる余地を示し、手前に置く、休む、相談、終了を選べることを一覧・本文・問いで確認した。

## 公開確認

- 最終差分の両レビューとPR/CIを確認してからsquash mergeする。Pagesと本番の一覧、詳細、書評の往復、共有画像と実画像はmerge後に確認し、結果を最終報告へ記録する。
- X/Instagram投稿、画像生成、既存納品の遡及公開は対象外。
