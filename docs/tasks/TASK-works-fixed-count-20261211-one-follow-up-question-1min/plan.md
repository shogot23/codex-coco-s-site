# Plan

## Task
- task-id: TASK-works-fixed-count-20261211-one-follow-up-question-1min

## Intent
固定件数のみを現行Markdown数に合わせる。期待40/実測41以外の結果はこの変更に含めない。

## Scope and Proposed Diff
scripts/work-import.test.mjsの次の2行だけを変更する。
    - test('all 40 current work Markdown files pass the narrow reader-copy guard', async (t) => {
    + test('all 41 current work Markdown files pass the narrow reader-copy guard', async (t) => {
    - assert.equal(names.length, 40);
    + assert.equal(names.length, 41);
reader-copy guardと全件loopは維持する。追加変更は行わない。

## Steps
1. この追補PlanGateと提案差分をClaude Code CLI / GLM-5.3でdiff reviewする。
2. blocking 0と親の証拠照合後、指定2行を更新する。
3. npm run test:worksを実行し、35/35 passとMarkdown 41件を別々に確認する。
4. 失敗が他にあれば停止して親へ報告。成功後は親タスクのWorks preview工程へ戻る。

## Verification
- git diff -- scripts/work-import.test.mjs が188行と190行の2行だけであること。
- test名とassert期待値が41に揃い、他の条件が保たれること。
- npm run test:works: node:test 35/35 pass。実Markdown数41。
- 対象ワークはpublished:falseを保つ。

## Approval
- approver: ユーザー（2026-12-11条件付き承認）、親が観測証拠を照合。
- reviewer: Claude Code CLI / GLM-5.3
- status: draft。reviewと親の確認まで実装しない。
