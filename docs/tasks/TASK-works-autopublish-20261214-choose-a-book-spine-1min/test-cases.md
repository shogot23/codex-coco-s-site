# Test Cases

## Task

- task-id: TASK-works-autopublish-20261214-choose-a-book-spine-1min
- related plan: `plan.md`

## Must Check

- [ ] delivery.jsonに記録された7点のSHA-256がすべて一致し、納品PNGが `1080×1350`。
- [ ] 対象slugと画像ファイル名が未使用で、関連レビュー `tsundoku-dokushojutsu` が公開済み。書名とtitleが完全一致する。
- [ ] `works:import --dry-run` が必須項目、分類ID、PNG寸法、公開レビュー、限定フレーズ検査を通す。
- [ ] 通常import後の対象Markdownが `published:false`、画像が納品PNGとbyte一致する。
- [ ] desktop/mobile previewで一覧、詳細、画像、手順、出典、本とのリンクを読める。previewがnoindexで、mobileに横はみ出しがない。
- [ ] 本文が本人の目線で、AIの調査事情や第三者レビュー視点を持ち込まない。本と本人の表現を公開レビューで確認する。引用・翻案、研究介入・未検証の短縮版を区別する。
- [ ] 困りごと→見方が変わる余地→選べる小さな一歩（手前に置く、休む、相談する、終える）の流れを一覧・本文・問いで確認する。
- [ ] 公開前は対象Markdownの `published` だけを変更する。slug、本文、画像、関連レビュー、出典は変えない。
- [ ] ビルド出力に対象URLと共有画像があり、公開ワークを意図せず下書き扱いしない。
- [ ] Claude GLM-5.3、OpenCode GLM-5.4の承認済み資料に対するレビューが成立し、blockingが0。
- [ ] PRの差分が範囲内で、CIがすべて成功し、merge可能。squash merge後のPages deploy成功を確認する。
- [ ] 本番の一覧・詳細・書評との往復リンク・共有画像・HTMLが参照する最適化画像を実URLで確認する。

## Command Checks

- [ ] `npm run test:works`
- [ ] `npm run verify:frontend`
- [ ] `npm run check:works-dist`
- [ ] `git diff --check`

## Manual Checks

- [ ] PCとモバイルのローカルpreviewを確認する。
- [ ] 公開一覧→詳細→書評、および書評→ワークを本番URLで確認する。
- [ ] OGP/Twitter画像とHTML参照画像を実URLから取得し、生成物とのSHA-256を比べる。

## Stop Conditions

- 既存ファイル・slug・画像の衝突、ハッシュ不一致、dry-run/preview/テスト/レビュー/CI/Pagesの失敗時は次の工程へ進まない。
- 固定件数テストの失敗を含め、承認範囲外のソース・テスト・仕様は変更しない。

## Out Of Scope

- X/Instagram投稿、他の納品物の公開、画像の生成・修正、共通UIの変更、元checkoutや他のworktreeの編集。
