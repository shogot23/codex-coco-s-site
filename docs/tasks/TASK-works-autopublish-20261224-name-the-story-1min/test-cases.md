# Test Cases

## Task

- task-id: TASK-works-autopublish-20261224-name-the-story-1min
- related plan: `plan.md`

## Must Check

- [ ] GLM応答検証エラーの記録はresponse/schema/target mismatchを正確に分類し、生payloadがないため原因詳細を推測しない。専用runnerの明示schema、対象hash、一応答、tools off、steps=2、600秒で実レビューが成立する。再発時の有界retryと停止点が記録される。
- [ ] 改訂Dの7点がreader job delivery.jsonのSHA-256と一致し、PNGが1080×1350で、site-work.jsonは開始時に `published:false`。
- [ ] 改訂Dのstaging site-work.jsonとPNGが原本とbyte一致する。dry-runと通常importには改訂D/site-work.jsonを絶対パスで指定し、生成PNGも原本とbyte一致する。inbox原本は変更されていない。
- [ ] slug `name-the-story-1min`、画像名、レビューID、書名が実物と一致し、mainの既存ファイルと衝突しない。
- [ ] 作業branchのbaseは `origin/main` の `6cbe0872af0444cd87087da366d98142e6ea34cc`。元mainのdirty差分、12/18 practice-question worktree、別件PR #223の内容を変更しない。
- [ ] 外部レビュー資料を送信前に確認し、秘密情報・個人情報が含まれない。検査したファイル、時刻、SHAをverification.mdに記録する。
- [ ] 公開済み書評 `koufuku-ni-naritai-nara-koufuku-ni-narou-to-shite-wa-ikenai` の書名と `bookTitle` が一致する。
- [ ] 研究原典に沿った方法・結果・限界の記載と、今回の短縮版が未検証である説明を維持する。
- [ ] reader worry、問い、見方の変化、任意の小さな選択が一覧・本文・振り返りを通じて読める。休む/相談/終了を選べる。
- [ ] 本人目線、公開書評で裏付けられる読書受け止め、読者の場面例の区別、AI調査事情・第三者レビュー表現の混入がない。
- [ ] dry-run出力が予定されたMarkdown/PNGの2パスと`published:false`を示し、衝突がない。import後は`cmp`でPNG一致、frontmatterの`published: false`を確認する。
- [ ] desktop/mobileプレビューで一覧・詳細・画像・本文・出典・関連書評との双方向link・noindexを確認する。
- [ ] 公開切替の差分は対象記事の `published` だけ。`test:works` / `verify:frontend` / `check:works-dist` / `git diff --check` が成功する。
- [ ] `git diff -- scripts/work-import.test.mjs` は固定件数テスト名と期待値の46→47のみ。guardや他のassertionに差分がない。
- [ ] 固定件数テストの変更はimport完了後・公開切替前に行い、名前と期待値だけ46→47に更新したことを確認してから `test:works` を実行する。
- [ ] distとPagesの一覧、詳細、書評link、共有画像、最適化画像が正常に出力・配信される。
- [ ] Claude CLI arch→diff/OpenCode GLM-5.4の最終レビューpacketは `pbi-input.md`、`plan.md`、`test-cases.md`、対象Works Markdown、固定件数test fileを対象にし、同一hash・blocking 0件で成立する。`verification.md` / `status.md` / dailyは事後記録としてpacket外にする。commit/PR/merge前にpacket hashとsource差分が同じことを確認し、変更時は両方を再レビューする。reviewer不成立時は許可された同一対象1回のretry後に停止し、異なるモデルへ置換しない。
- [ ] `verification.md`と`status.md`に検証結果・review hash/状態・未解決/advisoryの扱いを記録し、dailyに要点を記録する。
- [ ] PRの変更ファイルが計画範囲内。CI成功、mergeableを確認してsquash merge。Pages配信後に本番を再確認する。

## Command Checks

- [ ] `npm run test:works`
- [ ] `npm run verify:frontend`
- [ ] `npm run check:works-dist`
- [ ] `git diff --check`

## Manual Checks

- [ ] 1440×900のdesktop previewでWorks一覧・対象detail・画像・本文・書評linkを確認する。
- [ ] 390×844のmobile viewportで同じ導線と横幅を確認する。
- [ ] build済みHTMLの一覧・detail・OG画像参照、480/1080 WebPを確認する。
- [ ] Pages本番の一覧・detail・関連書評・画像URLとHTML内参照を確認する。
- [ ] Pages結果を反映したstatus/daily closeout PRが別branch/PRでレビュー・CI・mergeされている。

## Optional Checks

- [ ] 領域固有の追加確認: 投稿操作が発生していないことを確認する。

## Out Of Scope

- SNS投稿、他のwork、既存記事の編集、inbox原本や制作jobの変更。
