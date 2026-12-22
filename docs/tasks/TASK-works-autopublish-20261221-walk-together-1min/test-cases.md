# Test Cases

## Task

- task-id: TASK-works-autopublish-20261221-walk-together-1min
- related plan: `plan.md`

## Must Check

- [x] source `site-work.json` / PNG SHAを入力記録と照合し、PNGが1080×1350である
- [x] `walk-together-1min` の記事・画像は最新mainに存在しない
- [x] 関連レビューは公開済みで、タイトルが「世界一効率がいい 最高の運動」と完全一致する
- [x] `rushed`、`habits`、`relationships` が既存taxonomyに含まれ、入力の手順と画像の3手順が合う
- [x] 本文とbookConnectionが本人目線で、AIの調査状況や第三者レビュー表現を含まない
- [x] HIITの説明と日常向けの翻案を区別し、研究対象・研究期間と短縮版未検証を保つ
- [x] 休む・相談する・ここで終える選択肢と体調不良時の安全案内を保つ
- [x] import時は対象記事を下書きに保ち、プレビュー後に対象記事だけ `published:true` へ変更した。他の既存記事は変更していない
- [x] 既存Works Markdown数45件を実測し、import後の純増1件を確認してから、`test:works` 実行前にテスト名・期待値だけを45→46に同期した
- [x] 変更差分がこのPlanGateの範囲内である

## Command Checks

- [x] `npm run works:import -- <absolute site-work.json> --dry-run`
- [x] `npm run works:import -- <absolute site-work.json>`（成功後 `published:false` を確認）
- [x] `npm run test:works`（35/35）
- [x] `npm run verify:frontend`（161 passed・7 skipped）
- [x] `npm run check:works-dist`
- [x] `git diff --check`

## Manual Checks

- [x] preview desktopで一覧、詳細、書影、3手順、出典、注意書き、関連レビューへの導線を確認
- [x] preview mobile viewportでも同じ導線と折り返しを確認
- [x] HTMLの画像altとpreviewのnoindexを確認
- [ ] 本番一覧・詳細・関連レビュー導線と、共有画像/配信WebPを実URLで確認

## Optional Checks

- [ ] 領域固有の追加確認: Claude GLM-5.3の全必要phaseとOpenCode GLM-5.4のレビュー成立、実モデル・対象hash・blocking 0
- [x] PlanGateで定めたfrontend検証: `npm run verify:frontend`（コンテンツと件数テストの変更のみだが全体検証を実施。161 passed・7 skipped）
- [x] 既存の強い verify がある場合はそれも実行する（`verify:frontend` と `check:works-dist` を実施。追加の強いverifyは該当なし）

## Out Of Scope

- 今回やらない確認: XやInstagramへの投稿、既存ワークの修正、他の固定件数やテスト内容の変更、原著全文に依存した説明の追加。
