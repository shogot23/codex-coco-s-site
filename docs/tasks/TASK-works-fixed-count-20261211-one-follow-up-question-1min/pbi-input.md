# PBI Input

## Task
- task-id: TASK-works-fixed-count-20261211-one-follow-up-question-1min
- date / owner: 2026-12-11 / gpt-6-luna

## Request and Goal
- import直後のnpm run test:worksで確認した、works Markdown固定件数の期待40/実測41だけを修正する。
- テスト総数35件を維持して35/35 passとする。work Markdown件数41とは区別する。

## Evidence
- base 4301341172c808c71835b0d121e99e171f59029d: src/content/worksは40件。
- import後: 41件。one-follow-up-question-1min.mdはpublished:false。
- npm run test:works: 35件中34 pass、1 fail。唯一のfailはscripts/work-import.test.mjs:188-190、expected 40 / actual 41。残り34件に失敗なし。
- 現行test script SHA-256: c805f05f1f9ba8e5dc43f1283fb9d7a8ff4a0a96ce6ebb3c20e73850be22130e。

## Scope
- 含める: scripts/work-import.test.mjsの188行目テスト名40→41、190行目assert期待値40→41の2行。本追補PlanGate 3点と親タスクstatus。
- 含めない: 他のテスト・guard・ロジック・原稿・画像・公開状態・設定・依存。

## Approval
- ユーザーは2026-12-11、この1件による固定件数40→41だけの条件付き変更を承認済み。
- Reviewer: Claude Code CLI / GLM-5.3。親はfailure証拠と差分を照合する。
- 他の失敗なら修正せず親へ報告。レビューと親の確認までtest scriptは未変更。
