# Plan

## Task

- task-id: TASK-works-autopublish-20261216-future-work-words-2min
- related pbi: `pbi-input.md`

## Intent

- 何を変えるか: 1件の新規ワークを既存の Works コレクションへ追加し、固定件数テストを実数に合わせる。
- なぜ今やるか: 今回の制作と配達の全ゲートが通過し、定期依頼の条件付き公開承認が有効になったため。

## Scope Declaration

- 変更対象ファイル:
  - `docs/tasks/TASK-works-autopublish-20261216-future-work-words-2min/pbi-input.md`
  - `docs/tasks/TASK-works-autopublish-20261216-future-work-words-2min/plan.md`
  - `docs/tasks/TASK-works-autopublish-20261216-future-work-words-2min/test-cases.md`
  - `docs/tasks/TASK-works-autopublish-20261216-future-work-words-2min/status.md`（Pages確認後に実績を記録する record-fast のローカル記録。公開PRには含めず、添付worktreeに保持）
  - `docs/tasks/TASK-works-autopublish-20261216-future-work-words-2min/daily-2026-12-16.md`（同上）
  - `src/content/works/future-work-words-2min.md` と `src/assets/works/future-work-words-2min.png`
  - `scripts/work-import.test.mjs` のテスト名・件数アサーション各1行（44→45）
- 変更しないもの: 元 checkout、既存コンテンツと画像、他の test、テンプレート、サイト共通 UI、制作物、SNS 投稿。

## Design Notes

- Visual thesis: 既存の作品詳細ページと 1080×1350 の完成画像を使い、ページ共通の余白・書影・導線を変えずに「焦りから少し先の職場の場面を思い浮かべる」流れを示す。
- Content plan: 本人の書評にある「どうしたいか」を手がかりに、未来の職場で言いたい一言から育てたい力を一語選ぶ。JSONの番号付き手順と完成画像の数字・文言が同じ順で対応することを確認する。研究課題と2分の翻案の違い、短縮版未検証、対象と中止目安を明記する。構造化フィールドは本文に重ねない。
- Interaction thesis: 気がかりから手順へ進み、試した後は一語のメモ・休む・相談する・ここで終える、どれも選べる。書評とワーク一覧へ移動できる。

## Parallel Work Check

- [ ] P1: 同時に進めるべき独立タスクが2つ以上ある
- [ ] P2: 各タスクの対象（ファイル・調査範囲）が完全に分離されている
- [ ] P3: 順序に依存がない（どちらが先でも成立する）

単一 writer とし、別作業へ委任しない。

## Implementation Steps

1. 本計画を Claude GLM-5.3 と OpenCode GLM-5.4 でレビューし、両方の blocking が0件になった後に承認を記録する。
2. 納品物のハッシュ・画像寸法・書評公開状態・既存 slug 衝突を確認し、`npm run works:import -- <site-work.json> --dry-run` を通す。
3. 依存関係をロックファイルから整え、対象を非公開状態で import する。`npm run works:preview` で desktop 1440×900 と mobile 390×844 の一覧・詳細を確認する。
4. 本文の手順・画像、出典、書評リンク、画像 alt、noindex、気がかり→見方の余地→選べる小さな一歩を照合する。`bookConnection`、`question`、`evidenceNote`、`safetyNote` は本文と別に表示され、本文と重複しないことを確認する。テスト件数だけが44件から45件になるため、既存テスト名と件数 assertion の2行だけを同期する。全記事ガードなど他の検査は保つ。
5. 下書き preview の目視確認と公開コピーの照合が成功した後、対象1件だけ `published: true` にする。
6. 公開状態の最終差分で `npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist` を順に実行する。失敗したら commit や次工程へ進まない。
7. 最終差分で Claude GLM-5.3 / OpenCode GLM-5.4 の blocking が0件であることを確認して commit、PR を作成する。PR の base/head、changed files、CI を確認する。merge 前に PR の最終差分を両 CLI で再レビューし、両方とも blocking 0件、CI 成功、mergeable と確認してから squash merge する。追加の人手承認は待たない。
8. Pages の deploy 完了後、公開一覧・詳細・関連書評との相互リンク・OG/Twitter 画像と配信画像バイトを確認し、実績が確定した時点で status と daily を record-fast として記録する。公開結果を事前に断定しないため、この2ファイルは公開PRに含めず、添付worktreeに保持する。

## Risks And Guards

- 想定リスク: 納品物と書評の不一致、既存 slug との衝突、固定件数 test の差分漏れ、本文と専用表示項目の重複、未公開 URL の誤配信。
- 回避策: dry-run と画像 SHA / 寸法 / 書評 title・published を確認し、衝突時は停止。preview は `WORKS_PREVIEW=1` の localhost のみ。preview で構造化4項目と本文に重複がないことを確認する。公開前に対象1件の flag と配信 URL を確認する。
- scope 外に見つけた事項の扱い: 変更しない。必須 gate に影響する条件が崩れた場合は次工程に進まず、理由と再開点を報告する。

## Verification

- 実行するコマンド:
  - `npm run works:import -- <site-work.json> --dry-run`
  - `npm run works:import -- <site-work.json>`
  - `npm run works:preview`（localhost の preview server）
  - `npm run test:works`
  - `npm run verify:frontend`
  - `npm run check:works-dist`
- 追加確認: localhost で desktop / mobile を目視、公開一覧・詳細・書評リンク・画像・出典・全手順を確認。PR CI / Pages run / 本番 URL も追跡する。

## Approval

- approver: Claude GLM-5.3 と OpenCode GLM-5.4。
- status: approved
- note: 公開/dev-critical。Claude arch / diff と OpenCode GLM-5.4 のPlanGateレビューで blocking 0件を確認。advisory は親担当の判断を含め execution record に記録した。今回の計画範囲で実装を開始する。

plan 承認前はコード変更しない。
