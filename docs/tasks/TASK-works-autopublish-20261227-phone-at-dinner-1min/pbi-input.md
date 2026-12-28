# PBI Input

## Task

- task-id: TASK-works-autopublish-20261227-phone-at-dinner-1min
- title: 『帳の向こう』「食卓でスマホをしまう1分」をサイト公開
- owner: Codex（単一writer）
- date: 2026-12-27

## Request Summary

- 依頼: 2026-12-27に新規修正済みの1件を、検証済みの既存納品物からサイト公開まで完了する。
- 背景: 定期制作の新規成功分に対する継続承認が有効。今回は審査資料をClaude CLI / OpenCode経由のZ.aiへ送る明示許可もある。

## Goal

- `phone-at-dinner-1min` を一覧・詳細・書評相互リンク付きで公開する。
- 画像、本文、出典、研究限界と制作時検証の一致を保ち、本番でページと共有画像を確認する。

## 並行PRマージ後の基準

- #245のmergeに伴い、現在の基準は`origin/main` `5001b07110539d3f8cbf6b6daeb5ab1b4372668a`。既存work Markdown 49件に今回の1件を加え、固定期待値を50件にする。

## Scope

- 含める: 既存納品物7点のhash/一致確認、PlanGate、取り込み、preview、公開フラグ、対象テストの固定件数を49から50へ更新、検証記録、12/27・12/28のdaily、レビュー、commit/PR/CI/squash merge、Pages確認。
- 含めない: 画像・原稿の再生成や修正、別作品、既存mainの変更、SNS投稿、公開文への内部パスや制作事情の記載。

## Constraints

- 対象はslug `phone-at-dinner-1min` の1件のみ。元作業ツリーは読み取り専用で扱う。
- `published:false` のdry-run直後取り込みから開始し、PC・モバイルpreview確認後に当該記事の`published`だけtrueにする。
- 計画・最終・merge前にClaude CLIのGLM-5.3とOpenCodeのGLM-5.4を実モデル証跡付きで通す。blocking、未レビュー、通信不成立の状態では次工程へ進まない。
- 今回の審査資料送信許可は、個人情報・秘密情報を除いた計画、原稿、検証記録、変更差分に限る。

## References

- `AGENTS.md`, `docs/parallel-dev-config.md`, `docs/works-publishing.md`, `docs/brand/reading-with-coco-*.md`
- 依頼で指定されたinbox納品、制作job記録、公開済み書評`src/content/reviews/tobari-no-mukou-kokubun-wakabayashi.md`
