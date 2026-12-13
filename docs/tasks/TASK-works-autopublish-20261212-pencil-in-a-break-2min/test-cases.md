# Test Cases

## Task

- task-id: TASK-works-autopublish-20261212-pencil-in-a-break-2min
- related plan: `plan.md`

## Must Check

- [ ] 固定仕様のslug `pencil-in-a-break-2min`、書名、関連レビューID `top-five-regrets-of-the-dying` と画像名が一致する。
- [ ] dry-runが、公開済み書評との関連・画像寸法・必須項目・限定フレーズ検査を通す。
- [ ] import直後は対象記事が `published:false` で、既存記事・画像を上書きしない。
- [ ] PC・mobileのpreviewで、一覧・詳細・画像・手順・本とのつながり・出典・書評リンクが読める。
- [ ] 本文に具体的な困りごとがあり、見方を変える余地を押しつけず、休息・相談・終了を含む小さな選択肢がある。
- [ ] 著者本人の目線、AI/第三者視点の排除、本・読書経験の根拠、引用/翻案と研究限界を確認する。
- [ ] 対象の `published` 以外に内容を変えず、他の納品や公開記事を変更しない。
- [ ] テスト・ビルド出力と本番HTML/画像の配信結果に下書きや未公開URLが混ざらない。

## Command Checks

- [x] `npm run test:works`
- [x] `npm run verify:frontend`
- [x] `npm run check:works-dist`
- [ ] 固定41件テストが実失敗した場合は原因を確認し、失敗原因が件数期待値だけの場合は、ユーザー承認済みの41→42の2行だけを修正し、全テストを再実行する。

## Manual Checks

- [x] PC viewportとmobile viewportでプレビューを確認する。
- [ ] 本番一覧→詳細→書評、および書評→ワークのリンクを確認する。
- [ ] Open Graph画像とHTML参照の最適化画像を実URLから取得し、ビルド出力とのbyte一致を確認する。

## Optional Checks

- [ ] 追加で必要な確認: 元のinbox PNGとサイトassetsのSHA-256一致。
- [ ] `npm run verify:frontend` は必須verifyとして実行する。

## Out Of Scope

- X / Instagramへの投稿、別の納品のサイト公開、固定件数テスト以外のテストやプロダクトUI変更。

## Execution Addendum (2026-12-14)

- `npm run test:works` failed only at `all 41 current work Markdown files pass the narrow reader-copy guard`: actual 42, expected 41 (`scripts/work-import.test.mjs:188,190`). The other 34 tests passed.
- The approved condition was met. Changed only the test name and expected count, 41 → 42; the test body and product behavior are unchanged. Re-run the complete suite before continuing.
- Preview used the required `npm run works:preview` on `127.0.0.1:4327` after the unrelated process holding that port exited. Desktop 1365×900 and mobile 390×844 verified the target listing/detail, loaded image, steps, source and review link, draft banner, `noindex,nofollow`, and no horizontal overflow.
- The complete `npm run test:works` passed after the two-line update (35/35). `npm run verify:frontend` passed on the retry outside the network-restricted sandbox: lint, typecheck (65 files, 0 errors/warnings/hints), build, and Playwright (153 passed, 7 skipped). The first attempt stopped only because its local Playwright server received `listen EPERM` on 127.0.0.1:4321; `lsof` showed no listener there.
- `npm run check:works-dist` passed: `Draft exclusion verified across dist:`.

## Execution Addendum (2026-12-14, after #238 merge)

- Fast-forwarded the isolated branch to `66a9e323806b620c9f3fd4d8208391b947b05c3d`. The merged baseline has 42 work Markdown files and the prior 41→42 test adjustment.
- Re-ran `npm run test:works`: 34/35 passed. The sole failure was the fixed-count assertion at `scripts/work-import.test.mjs:188,190`, actual 43 versus expected 42; no other test failed.
- This is the parent-approved, count-only condition. Update only the test name and expected count, 42→43, then rerun the complete suite. No article, image, or unrelated files are part of this adjustment.
- Applied only those two lines; `npm run test:works` then passed all 35 tests.
- The exact two-line diff and count evidence were reviewed in the approved limited packet (SHA `8740f3ab4ee250fb516422c36796f5d1efb771a0262947b27bba1a15e8988210`). OpenCode 2.4.2 / `zai-coding-plan/glm-5.4` returned `review_received`, `pass`, blocking 0. Claude CLI actual model `glm-5.3` returned the required `diff` phase, `ok:true`, blocking 0; one nonblocking advisory describes the pre-existing maintenance cost of this fixed count. The initial Claude response used the wrong phase and was not counted.
- On base `66a9e323806b620c9f3fd4d8208391b947b05c3d`, `npm run verify:frontend` passed lint, typecheck (65 files, 0 diagnostics), build, and Playwright (155 passed, 7 skipped). The first sandbox attempt failed only when binding the local Playwright server to 127.0.0.1:4321; `lsof` confirmed no listener, and the same command passed with loopback access permitted. `npm run check:works-dist` also passed.
- Rechecked the current base with the documented `works:preview` on 127.0.0.1:4327. At 1365×900 and 390×844, the target detail and 43-item list rendered, the work and review linked in both directions, preview pages were `noindex,nofollow`, the image loaded, and the document fit the mobile viewport. The preview server was stopped afterward.
