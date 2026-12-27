# PBI Input

## Task

- task-id: TASK-works-autopublish-20261227-reader-next-step-2min
- title: 「読み手の一歩を描く2分」をサイト公開
- owner: gpt-6-luna / max（親セッション記録で確認済み）
- date: 2026-12-27 JST

## Request Summary

- 12/25回に新しく完成し7点の一致確認まで済んだ「読み手の一歩を描く2分」を、サイトでプレビューして公開する。
- 背景: 本人の今回分に限ったサイト公開指示と、works-publishing.mdの定期制作向け継続承認が適用される。

## Goal

- 達成したいこと: 既存書評「生成AIで世界はこう変わる」へつながるワーク1件を公開する。
- 完了条件: 下書きのdesktop/mobile確認、研究と本人視点の確認、必須テスト、両レビュー、PR/CI/Pages、公開HTMLと画像の本番検証が完了する。

## Scope

- 含める: 新規reader-next-step-2min 1件、固定件数テストの今回分更新、PlanGateと完了記録。
- 含めない: ほかの作品・過去のinbox・SNS投稿・画像生成・自動化設定変更。

## Constraints

- 既存運用との整合: docs/works-publishing.md とブランド4点チェックに従い、下書きpreview後に対象だけ公開する。
- 触ってよいファイル: 新規ワークMarkdown/PNG、scripts/work-import.test.mjsの48→49、今回E2Eで判明したpurchaseLinks書誌形式の読み取り互換を保つtests/e2e/works.spec.tsの最小修正、当taskディレクトリ内のPBI/plan/test-cases/statusとdaily-2026-12-27.md。
- 入力: inbox/work/2026-12-27_2230_reader-next-step-2min/site-work.json。SHA確認済みの今回納品7点のみ。
- 開始時の最新base: origin/main 37ed149331a4245c177108597ded261995669aa5。元worktreeはdirtyのため編集しない。
- 検証時の追加条件: 既存書評のpurchaseLinksが1行JSON配列の場合、複数行YAMLだけを読む既存E2E抽出が対象の実URLを0件と誤認した。JSON配列と複数行YAMLの両形式から購入URLを抽出できるようテスト側だけを修正し、実ページのURL一覧と原稿記載URLの完全一致・重複なしの検査は維持する。既存書評やリンク、本番挙動は変更しない。

## References

- AGENTS.md、docs/parallel-dev-core.md、docs/parallel-dev-config.md
- docs/works-publishing.md、docs/brand/reading-with-coco-brand-strategy.md
- docs/brand/reading-with-coco-content-guidelines.md、docs/brand/reading-with-coco-ai-operations.md
- src/content/reviews/seisei-ai-de-sekai-wa-kou-kawaru-imai-shota.md

