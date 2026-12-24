# Test Cases

## Task

- task-id: TASK-works-autopublish-20261224-practice-question-2min
- related plan: `plan.md`

## Must Check

- [x] 作業開始時に新worktreeが最新 `origin/main` 6cbe087基点でcleanであることを確認済み。12/24改訂版delivery 7点のSHAが一致し、旧版を取り込んでいない。
- [x] 新PNGは1080×1350。dry-runでは書き込まず、通常importで追加したPNGが新納品原本とbyte一致する。
- [x] 書名・公開済み関連review・taxonomy値・出典URL・slugが有効で、初期 `published:false`。
- [x] 一覧の仕事のミスと夜までの自責から、詳細の一件に問いを添える手順・次の工夫・休む/相談/終了の選択肢へつながる。
- [x] 読者例が仮例とわかる。bookConnection / bodyは本人目線で、本人の実践・読了を推測しない。研究の写真課題、今回の翻案、未検証の短縮版を区別し、安全な対象範囲と中止目安を保つ。
- [x] PCとmobileのpreviewで一覧・詳細・画像・手順・出典・関連レビュー導線を確認。draft previewはnoindex/nofollow、横はみ出しなし。
- [x] 対象だけを `published:true` にした後、production用の詳細ページはindex可能な状態で、レビューとの相互リンクが動作する。
- [x] `npm run test:works` の全テストを保持。開始時のbase `6cbe087` は46件で、初回の期待値を46→47へ更新した。PR #244がmainに入った後の最新base `abf6fb7` は47件。このPRで増える1件だけをテスト名と期待値47→48へ更新する。
- [x] `verify:frontend` と `check:works-dist` が通り、詳細HTML・480/1080画像・共有画像を出力する。
- [ ] CIとmerge可能状態が確認できる。squash merge後のPages runがmerge SHAに対応し、本番ホームのワークCTA、一覧の対象ワーク・詳細・レビューリンク・画像を確認する。SNS投稿なし。

## Command Checks

- [x] `npm run works:import -- <絶対site-work.json> --dry-run`
- [x] `npm run works:import -- <絶対site-work.json>`
- [x] `npm run test:works`（今回分のみ固定件数を46→47に更新後、35/35）
- [x] 最新base `abf6fb7` を統合後に `npm run test:works`（固定値47→48、35/35）
- [x] `npm run verify:frontend`（163 passed、7 skipped）
- [x] `npm run check:works-dist`
- [x] 最新base統合後に `npm run test:works-preview`（desktop/mobile 108/108）
- [x] 最新base統合後に `npm run verify:frontend`（165 passed、7 skipped）と `npm run check:works-dist`

## Manual Checks

- [x] body / list entry / imageAlt / question / evidenceNote / safetyNoteを改訂版原稿・画像・書評証拠と照合する。
- [x] draft previewのdesktop/mobileを見て、一覧→詳細→レビュー、段落・画像・手順・出典の読みやすさ、noindex/nofollow、横幅を確認する。
- [ ] live productionのホームのワークCTAから一覧へ進み、対象ワーク・詳細・関連review往復・公開可能なrobots/canonical状態、共有画像・最適化画像のHTTP応答と配信byteを確認する。

## Out Of Scope

- 12/18・12/21旧版の取込、SNS投稿、画像の再生成、固定件数以外のテスト修正。
