# Test Cases

## Task

- task-id: TASK-works-autopublish-20261228-keep-a-work-habit-1min
- related plan: plan.md

## Must Check

- [x] 7点のSHA-256が元の納品に対して一致し、今回のsite import前の再確認として記録される。関連書評 `retsu` は公開済みで、本名が一致する
- [x] slug・画像に衝突がない。dry-run成功後の通常importで対象1件だけが追加され、`published:false` が維持される
- [x] 取込PNGが入力とbyte一致し、寸法が1080×1350
- [x] desktop/mobile previewで一覧・詳細・画像・全手順・出典・書評相互リンクが見える。previewはnoindex
- [x] public copyが本人目線で、本への問い・日常への翻案・研究限界・未検証が一致し、休む/相談/終了の選択肢が残る
- [x] 昇進と会議の場面が仮想例として読め、本人の実話に見えない
- [x] 研究の説明は大学生への課題成績提示と自己評価に限り、職場の工夫選択やこの短縮ワークの効果を示唆しない
- [x] 本から受け取った問いが公開書評 `retsu` の41・50・65〜69行と一致する
- [x] preview合格後に対象作品の `published` だけtrueになる
- [x] 最新mainの50件に新作1件を加え、固定件数のテスト名と期待値が51件と一致する
- [x] scope外のファイル変更がない

## Command Checks

- [x] `npm run test:works`
- [x] `npm run verify:frontend`
- [x] `npm run check:works-dist`

## Manual Checks

- [x] 画像・本文・書名・出典・手順の一致を確認する
- [x] 書評を参照した行と問いの一致を確認する
- [ ] 本番サイトの一覧と詳細を開き、書評への往復リンクをたどる
- [x] 元PNGのSHA-256を入力・取り込み直後に照合し、ローカルdistの480.webpと1080.webpのSHA・寸法・HTML参照を確認する。WebPのSHAは元PNGのSHAと別に記録する
- [ ] 公開HTMLの `og:image` と `twitter:image` が指す1080.webpと一覧の480.webpについて、本番配信の実バイトSHA・表示・寸法をローカルdistと比較する

## Out Of Scope

- 今回の新作以外の修正・再公開、X投稿、画像の作り直し、既存UI・関連書評の変更
