# Test Cases

## Task

- task-id: TASK-works-autopublish-20261216-future-work-words-2min
- related plan: `plan.md`

## Must Check

- [ ] 取込元 JSON の SHA-256 が承認済みの `08a8ee24b449b64b6221ef9df6416959496a7106423af7b2aef3e801aa0b3dd8` と一致する。
- [ ] 画像が 1080×1350 PNG で、SHA-256 が `e4912b90eecae5ec427c8b08c9dc14ac086dac22176468daecb965dfbda44881` と一致する。
- [ ] 書評 `risukiringu-cho-nyumon` が公開済みで、title が `リスキリング超入門` と一致する。
- [ ] `future-work-words-2min` の Markdown / PNG がまだ存在せず、import dry-run と実行後も新規1件のみ追加される。
- [ ] 下書き中は公開一覧に掲載されず、preview 詳細には未公開・noindex が表示される。
- [ ] site-work.json の番号付き手順と画像の数字・文言の対応、出典、手順への CTA、関連書評リンク、一覧へ戻るリンクを desktop / mobile で確認する。
- [ ] `bookConnection`、`question`、`evidenceNote`、`safetyNote` が本文と別に表示され、本文で重複していない。
- [ ] 気がかり→見方を変える余地→選べる小さな一歩が本文・振り返りにあり、休む・相談・ここで終える選択肢も伝わる。
- [ ] 本人の経験を創作せず、研究の課題と今回の翻案を分け、短縮ワーク未検証と中止目安を示す。
- [ ] `npm run test:works` の固定件数だけが44→45へ変わり、全記事ガードと他のテストが維持されている。
- [ ] 公開時は対象1件のみ `published: true` で、別記事や共通 UI に差分がない。

## Command Checks

- [ ] `npm run works:import -- <site-work.json> --dry-run`
- [ ] `npm run works:import -- <site-work.json>`
- [ ] `npm run works:preview`
- [ ] `npm run test:works`
- [ ] `npm run verify:frontend`
- [ ] `npm run check:works-dist`
- [ ] CI と Pages deploy が成功する。

## Manual Checks

- [ ] localhost preview の desktop 1440×900 と mobile 390×844 を確認する。
- [ ] 画像、alt、本文、出典、関連書評との往復導線を確認する。
- [ ] 公開後の一覧・詳細・canonical・共有画像 URL と配信画像の byte を確認する。

## Optional Checks

- [ ] 追加の UI 変更はしない。ページの既存スタイルと first viewport は変えない。

## Out Of Scope

- 今回やらない確認: SNS 投稿、別ワークの公開、既存ページの見直し。
