# Plan

## Task

- task-id: TASK-works-autopublish-20261205-listen-to-the-unease-2min
- classification: publish/dev-critical
- base: `origin/main` / `0330c8ef70e5b5755fab757f69d849b8fd177acb`
- worktree: `/private/tmp/coco-site-listen-to-the-unease-2min-20261205`
- branch: `codex/works-autopublish-20261205-listen-to-the-unease-2min`

## Intent

- visual thesis: 既存のワーク詳細の読みやすさを保ち、今回の原本画像をページの中心に置く。UIは変えない。
- content plan: 夏帆の読後の問いから、日常の小さな引っかかりを聞き直す2分の翻案へつなぎ、相談・休む・終える選択も残す。
- interaction thesis: 一覧から詳細、手順、出典、関連レビューへ迷わず進める。PCとmobileで同じ内容に届く。

## Scope Declaration

- 変更予定: このtask folderの `pbi-input.md` / `plan.md` / `test-cases.md` / `status.md` / `daily-2026-12-05.md`、`src/content/works/listen-to-the-unease-2min.md`、`src/assets/works/listen-to-the-unease-2min.png`。
- 条件付き: `npm run test:works` がこの追加による固定件数だけで失敗した場合、失敗ゲートで停止し、test名と期待値だけの最小修正をPlanGateに追記して親の承認・必要レビュー後に変更する。
- 変更しない: 元main、inboxとStudio task-record、history、他作品、共通UI、X/Instagram投稿。
- 並列化: なし。import、公開フラグ、検証と公開は単一writer。

## Implementation Steps

1. 元本7点のSHAとdelivery proof、JSONの `published:false`、関連review/書名/taxonomy、slug・asset衝突を確認する。
2. `npm run works:import -- <absolute site-work.json> --dry-run` を実行し、成功時のみ通常importする。生成Markdownは `published:false`、PNGは原本とbyte一致を確認する。
3. localhost:4327のnoindex previewを開き、PCと同じbrowserのmobile viewportで一覧・詳細・画像・手順・出典・関連reviewを確認する。本人目線、AI/第三者視点の排除、根拠、翻案と研究限界、悩み→見方の余地→選べる一歩を照合する。
4. プレビュー確認後、適用される事前ゲートを再確認してから対象の `published` のみtrueにする。直後に `npm run test:works` を実行し、失敗したらそこで停止する。固定件数だけの失敗でも、最小修正のPlanGate追補と親の確認までは変更しない。
5. `test:works` 成功後に `npm run verify:frontend` → `npm run check:works-dist` を順に実施する。必要な現行reviewを成立させ、追加資料の外部送信が必要なら個別承認を得てから行う。
6. 全レビュー・検証が成功した後にのみ差分を確認し、commit/push/PR、CI/merge可能状態、squash merge、Pagesと公開一覧・詳細・双方向リンク・共有画像・配信画像を確認する。

## Risks And Guards

- リスク: dirty元worktreeとの混在、原本不一致、slug衝突、コピーの出所・研究範囲逸脱、テスト件数の固定値、外部レビュー未承認。
- 対応: cleanの専用worktree、原本hash照合、dry-run、PC/mobile preview、各ゲートごとの停止、送信前の対象/SHA確認。
- scope外の改善は行わず、親へ再開点と証拠を返す。

## Verification

- `npm run works:import -- <absolute site-work.json> --dry-run`
- `npm run works:import -- <absolute site-work.json>`
- `npm run test:works`
- `npm run verify:frontend`
- `npm run check:works-dist`
- desktop/mobile preview、原本cmp/SHA/dimensions、公開HTMLと関連リンク、CI/Pages/実URLを確認。

## Approval

- approver: parent coordinator `/root`
- status: approved
- note: 2026-12-05に親エージェントが対象ワーク限定scopeを確認・承認。時系列はdraft import/preview→適用事前ゲート確認後にpublishedのみtrue→test:works→失敗時停止→残りの検証・必要review→PR。固定件数テスト修正は失敗再現と最小差分PlanGate追補の確認まで未承認。サイト公開の継続承認は `docs/works-publishing.md` 冒頭と保存タスクに基づく。外部review送信対象の追加は別途承認が必要。

## Fixed-count failure addendum (2026-12-05)

- `npm run test:works` ran after preview review and changing only this target's `published` to true. Result: 34/35 passed, 1 failed at `scripts/work-import.test.mjs:188-190`.
- Base `origin/main` contains 39 work Markdown files; after this target import, actual is 40 while assertion expects 39. No other test failed.
- Proposed minimum repair: at line 188, change the test label from “all 39 current work Markdown files...” to “all 40 current work Markdown files...”; at line 190, change only expected count `39` to `40`.
- Parent `/root` reviewed the failure evidence and approved this exact two-line correction on 2026-12-05. No other test lines are authorized. The current published flag remains local to this isolated, unmerged branch.
