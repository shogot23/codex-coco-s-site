# Plan

## Task

- task-id: TASK-works-autopublish-20261221-walk-together-1min
- related pbi: `pbi-input.md`

## Intent

- 何を変えるか: 既存のWorks形式で新規1件と確定画像を追加し、プレビューとレビューを通して公開する。増加分を受け入れるため、既存の固定件数テストの期待値だけ45から46へ同期する。
- なぜ今やるか: ユーザーの継続承認に含まれる、今回の新規成功分である。

## Scope Declaration

- 変更対象ファイル:
  - `src/content/works/walk-together-1min.md`
  - `src/assets/works/walk-together-1min.png`
  - `scripts/work-import.test.mjs` の固定件数テスト名と期待値45→46
  - `docs/tasks/TASK-works-autopublish-20261221-walk-together-1min/*`
  - `inbox/daily/2026-12-22.md` に当日分の記録
- 変更しないもの: 既存の書評・ワーク・画像、他のテストや設定、共通UI、元のdirty checkout、制作原本、SNS。

## Visual / Content / Interaction Thesis

- visual thesis: 玄関からパン屋さんへ続く道と、軽く跳ねるココちゃんの納品画像で「誰と、いつ、どこまで？」を見える形にする。既存のWorks画像表示を使う。
- content plan: 運動の時間が取れない悩みから始め、家族や友人と元気に過ごしたいという本人の願いを示す。HIITの紹介と日常向けの散歩案を区別し、1分の想像、任意の選択、休む・相談・終了の余地を渡す。研究の対象と期間、短縮版未検証を記す。
- interaction thesis: 既存のWorks一覧から詳細を開き、画像と3手順を読み、出典と関連レビューを行き来できる。UI挙動は追加しない。

## Parallel Work Check

- [ ] P1: 同時に進めるべき独立タスクが2つ以上ある
- [ ] P2: 各タスクの対象（ファイル・調査範囲）が完全に分離されている
- [ ] P3: 順序に依存がない（どちらが先でも成立する）

制作物の統合・サイト変更・検証を一人のsingle writerが順番に行う。

## Implementation Steps

1. 7点納品のうちサイト入力JSONとPNGのハッシュ・寸法、既存slug、レビューのtitle/public状態、分類ID、出典、本人の視点、手順と画像の一致を確認する。コピーは本人目線、AI調査・第三者レビューの説明なし、本の根拠と本人の経験を区別し、研究結果を1分の短縮版へ転用しない。
2. 最新mainの既存Works数45件を実測し、テストが全Markdownを数えることを確認する。件数テストの同期は、通常import後に1件増えたことを確認してから、`test:works` の実行前に行う。
3. `works:import --dry-run` 成功後に通常importし、対象2ファイルだけが追加されて記事が `published:false` であること、画像のSHAが一致することを確認する。その後、固定件数テスト名・期待値だけを45→46へ同期する。
4. `works:preview` をデスクトップとモバイルviewportで確認する。一覧・詳細・alt・画像・3手順・全URL・evidenceNote・safetyNote・関連レビュー導線・noindexを目視する。本文の4点チェック（本人目線、AI/第三者表現なし、根拠と経験、引用/翻案と研究限界）も行う。合格後に対象記事だけ `published:true` にする。
5. `npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist`、`git diff --check` を実行する。失敗時は次のゲートへ進まない。テスト数同期後にも失敗した場合は停止する。
6. Claude GLM-5.3の必要phase、OpenCode経由GLM-5.4審査を全て成立させ、blocking 0と対象差分を確認後にcommit・push・PRへ進む。CI成功、PR状態と差分、merge可能状態、merge前Claudeレビューを確認してsquash mergeする。
7. Pages deploy完了後に本番の一覧・詳細・関連レビュー往復リンク・HTMLの画像参照・配信WebPを確認し、`status.md` と当日記録を更新する。

## Risks And Guards

- 想定リスク: 入力・画像の不一致、slug衝突、書誌や分類の誤り、本人目線からの逸脱、研究内容の過剰な一般化、プレビュー・CI・Pagesの失敗。
- 回避策: manifest hashとdry-runで入口を確認し、レビューとプレビューを公開前に完了する。研究では計画介入の集団結果と今回の短縮版を分ける。体調不良時の休息と、任意の終了・相談を保つ。
- scope 外に見つけた事項の扱い: 変更せず、`status.md` と親への報告に記録する。

## Verification

- 実行するコマンド:
  - `npm run works:import -- <absolute site-work.json> --dry-run`
  - `npm run works:import -- <absolute site-work.json>`
  - `npm run works:preview`
  - `npm run test:works`
  - `npm run verify:frontend`
  - `npm run check:works-dist`
  - `git diff --check`
- 追加確認: source hash、画像SHA/寸法、下書き状態、デスクトップ/モバイルpreview、Claude/OpenCode review、CI、squash merge、Pagesの実URLと画像の配信内容。

## Approval

- approver: ユーザーの継続承認（親タスクで確認済み）
- status: approved
- note: 今回の1件について取り込みからPR、squash merge、Pages本番確認まで実施する指示に基づく。親タスクの追加指示により、純増1件を受ける固定件数テストのテスト名・期待値45→46のみを本PlanGateへ含める。他のテスト修正はしない。個人情報・秘密情報を除いた計画、原稿、検証、差分をClaude CLIとOpenCode経由で送ることが承認されている。SNSは対象外。
