# Input Check

確認日時: 2026-12-30 14:02 UTC

## 入力7点

納品記録のSHA-256をファイル単位で再計算し、すべて一致した。PNGは `sips` で1080×1350を確認。制作記録は、正本とのbyte一致、原寸/360px目視、OCR、最終検証、history追記、制作レビュー完了を記録している。

| ファイル | SHA-256 |
| --- | --- |
| `私が間違っているかもしれない_声色を決めずにおく1分.png` | `2fe7e179eb1bf61bd283fc052d44a786fd5551825b028b93efb426ed5127da19` |
| `report.md` | `7b6f44e797e61151ae5b7f4b067c92771f096284cfda865a4eadca6e2d614161` |
| `x-post.txt` | `725da21354bb805f5256210711d7e5a1cb4c859bba75330cd29b950bc74f68ad` |
| `sources.md` | `f2a9a917af7021d2802155e8bee77dc29cd8f76d9da62a4b0428f70a5db18b40` |
| `frozen-spec.md` | `e85909d5fb6d35e133338cc418e4c1cddc8ce07e95b8f1c01f24541b02ca6497` |
| `verification.md` | `e0a9fbd5345b76a3c7a0b0b01d10303a18c85afc5c013e3da55cdeccc1de18c4` |
| `site-work.json` | `5772f801abdfea0d6552c93993ca7989632edae80601977f257a61c7f386e276` |

## 作品と公開書評

- JSON `version=1`, `slug=two-tones-1min`, `published=false`, `durationMinutes=1`。
- `relatedReview=watashi-ga-machigatteru-kamosirenai`。公開レビューの `title` と `bookTitle` はどちらも `私が間違っているかもしれない`。
- 既知taxonomy: moods `uneasy`, `reflective`; concerns `relationships`, `work`。すべて `work-taxonomy.json` に存在。
- JSONはこの画像名を指定し、`## 用意するもの`、`## 手順`、番号付き3手順を含む。参照出典URLはHTTPS。
- 画像内の見出しと手順は、固定仕様および納品記録の原寸/360px確認と一致する。詳細の文字・本文はpreview時に再確認する。
- 質問文は固定仕様・制作検証に「本人の問い」として記録された凍結済みコピー。`私` は著者の一人称で書かれた内省用の問いとして扱い、ユーザーの体験を事実として加える表現ではない。サイト段階では原文を維持し、previewで質問文の文脈・表示位置を確認する。

## 最新mainと衝突

- GitHubのdefault branchは `main`。GitHubのcommit検索で最新main commitを `7fe34c82ad3d3011e04945958b2cc111ad86278d` と照合し、ローカル `origin/main` 参照も同じSHA。
- そのcommitにslug `two-tones-1min` の記事/画像はなく、関連書評は公開済み。
- `scripts/work-import.test.mjs` の固定件数は51。追加1件の後は52を期待する。

## 実装コマンドの根拠

- `package.json` に `works:import`, `works:preview`, `test:works`, `verify:frontend`, `check:works-dist` が定義される。
- importはtaxonomy、公開中レビューのtitle、HTTPS sources、PNG寸法、文章ガード、slug/画像衝突を検査する。dry-run後に書き込み、importした記事は必ず `published:false` とする。
- `check-works-dist` は全workの文章ガードを検査し、公開workだけのHTMLと480/1080 WebPを確認する。
- これは入力/仕様の事前確認で、preview・テスト・公開出力・PR/Pagesの結果を示さない。各後続工程で実行結果を別記録する。
