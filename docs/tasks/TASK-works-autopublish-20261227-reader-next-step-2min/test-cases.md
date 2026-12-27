# Test Cases

## Task

- task-id: TASK-works-autopublish-20261227-reader-next-step-2min
- related plan: plan.md

## Must Check

- [ ] 7点入力SHAが指定どおりで、slug/画像の衝突なし。関連書評の書名一致・公開済みを確認
- [ ] dry-run/通常import成功。新規Markdownと画像だけを追加し、PNGが1080×1350・byte一致。初期publishedはfalse
- [ ] desktop/mobile previewで一覧、詳細、画像、3手順、出典、書評リンクと戻り導線が読める
- [ ] 悩み→受け手の目で見直す余地→一語を直すか、休む/相談/終了を選べる流れ
- [ ] 本人の声、研究対象と限界、日常向け翻案、短縮版未検証、中止目安を確認
- [ ] bookConnectionと本文が本人の目線で、AIの調査状況や本人の公開レビューを第三者として説明していない
- [ ] 本の内容と本人の経験の根拠を確認し、読了・経験を推測していない
- [ ] 本からの引用/著者の方法と日常向け翻案を区別し、研究限界・短縮版未検証を保つ
- [ ] preview合格後、最終差分レビュー前に対象だけpublished=trueへ変更。merge/Pages公開は両レビュー通過後
- [ ] 固定件数テスト名・期待値を48→49へ更新
- [ ] 1行JSON配列はfrontmatterからJSON.parseし、現行の複数行YAML配列抽出はそのまま使う。期待URLは現行テストと同じもしもURLに絞る。期待URLの非空・文字列の完全一致・実ページ側重複なし・target/rel安全属性を保ち、対象ケースを除外しない
- [ ] 差分に対象ワークMarkdown/PNG、件数テスト、tests/e2e/works.spec.tsのpurchaseLinks読み取り互換修正、task記録以外がない

## Command Checks

- [ ] npm run test:works
- [ ] npm run verify:frontend
- [ ] 初回E2E失敗を修正後、npm run verify:frontendを再実行し、新規JSON配列書評のround-tripと既存YAML配列書評を含む全round-tripを確認
- [ ] npm run check:works-dist

## Manual Checks

- [ ] previewとdist画像・読者向け文章を目視する
- [ ] Pages一覧/詳細/書評相互リンクと共有・最適化画像を確認する

## Out Of Scope

- 過去inbox、他作品、SNS投稿、画像変更、共有設定の更新

