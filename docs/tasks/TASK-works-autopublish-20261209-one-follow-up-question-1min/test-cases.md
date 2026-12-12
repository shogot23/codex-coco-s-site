# Test Cases

## Task

- task-id: TASK-works-autopublish-20261209-one-follow-up-question-1min
- related plan: docs/tasks/TASK-works-autopublish-20261209-one-follow-up-question-1min/plan.md

## Must Check

- [ ] 納品manifest記載の7ファイルすべてが一致し、PNGが1080×1350・指定SHAである。再生成・再圧縮をしていない。
- [ ] dry-runが成功し、slug・bookTitle・relatedReview・分類・手順・出典・画像を読み込める。既存slug/画像の衝突がない。
- [ ] 通常import後のMarkdownはpublished:falseで、対象記事・画像だけが追加される。
- [ ] Worksプレビューの一覧と詳細がPC・mobileで表示される。カードと詳細の画像、タイトル、本文、番号付き手順、出典、関連レビューリンクを確認する。
- [ ] 関連レビューから対象ワークへ戻れる。ページ内の出典URLが想定した本、Huang et al.原典と訂正に対応する。
- [ ] 公開文はユーザー本人の目線で、本の着想と日常向け翻案を区別する。研究1・2Aおよび質問分類の確認範囲、短縮版未検証、休止・終了・相談の選択肢を保つ。
- [ ] プレビュー合格後の公開差分は対象Markdownのpublished変更だけである。
- [ ] 完了フローが「具体的な困りごと→無理のない見方の余白→休息・相談・中断も含む選べる一歩」になっている。

## Command Checks

- [ ] npm run works:import -- /Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-12-09_2212_one-follow-up-question-1min/site-work.json --dry-run
- [ ] npm run works:import -- /Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-12-09_2212_one-follow-up-question-1min/site-work.json
- [ ] npm run works:preview
- [ ] npm run test:works immediately after import and again after published changes
- [ ] npm run verify:frontend
- [ ] npm run check:works-dist
- [ ] Claude review gateの必須phaseが構造化結果・実モデル・blocking 0で成立する。
- [ ] 各公開検証は作業記録とSHAを残す。固定件数テストが期待40件/実測41件だけで失敗した場合は次段階に進まず、結果とログを記録した追補PlanGateへ戻す。Claudeレビュー後の修正は承認済みのテスト名40→41、assert値40→41の2行だけ。

## Manual Checks

- [ ] 公開前にlocalhost previewでdesktop/mobileの一覧と詳細を確認する。
- [ ] 公開ビルドの一覧・詳細・関連レビューの相互リンク・画像・共有メタデータを確認する。
- [ ] GitHub上で対象差分、head CI、merge可能状態、squash mergeを確認する。
- [ ] Pagesの完了をmerge SHAで特定し、公開URLが200応答することとHTML参照画像のbyte一致を確認する。
- [ ] 元repoのdirtyな差分と既存worktreeを変更していないことを確認する。

## Optional Checks

- [ ] 領域固有の追加確認: 公開画像寸法とdist生成480/1080画像を確認し、HTMLが参照する画像のSHAを記録する。
- [ ] frontend変更時はnpm run verify:frontend。
- [ ] check:works-distを通し、未公開下書きの漏出がないことも確認する。

## Out Of Scope

- X/Instagramへの投稿、他のinbox納品物の公開、画像再生成、既存ページ/UIの改修。
- 2026-12-11のユーザー承認対象一覧を越える資料・モデル・送信先への送信、および親への対象別SHA提示前の送信。
