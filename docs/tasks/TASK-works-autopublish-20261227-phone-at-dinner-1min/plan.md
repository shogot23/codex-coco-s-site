# Plan

## Task

- task-id: TASK-works-autopublish-20261227-phone-at-dinner-1min
- related pbi: `pbi-input.md`

## Intent

- visual thesis: 既存の4:5図解をページの主画像として、一覧から詳細まで読み順と見やすさを保つ。
- content plan: 食卓で通知が気になる悩み、本から考えた1分の翻案、続ける・休む・相談・終える選択肢、研究限界を一続きで示す。
- interaction thesis: ワーク一覧から詳細へ進み、詳細から公開書評へ戻れる導線を維持する。

## Scope Declaration

- 変更対象: `src/content/works/phone-at-dinner-1min.md`, `src/assets/works/phone-at-dinner-1min.png`, `scripts/work-import.test.mjs`の48件固定期待値、taskディレクトリ内のPlanGate/verification/status、`inbox/daily/2026-12-27.md`。
- 変更しない: 納品原稿・PNG、既存レビュー、他ワーク、サイトUI/設定、元作業ツリー、SNS。

## Parallel Work Check

- P1/P2/P3: この作業は取り込み・検証・反映が順序依存のため単一writerで行う。追加委任なし。

## Implementation Steps

1. 最新`origin/main`、納品7点のSHAと記録上のcmp、slug/画像/bookの衝突を再確認し、作品ファイル数とテスト固定値の現況を実測する。delivery count=54は履歴総件数として扱い、作品数とは混同しない。
2. この承認済み計画をClaude CLI/GLM-5.3とOpenCode/GLM-5.4で審査する。送信資料は計画のみとし、実CLI・実モデルID・実行日時・対象hash・結果を記録する。
3. 絶対パスの`site-work.json`で`works:import --dry-run`、続けて通常import。直後に`published:false`を確認する。
4. `works:preview`でPC・モバイルの一覧/詳細、画像、手順、出典、書評導線と本人視点の文章を確認する。
5. 対象だけ公開し、48→49件の期待値を同期。`test:works`、`verify:frontend`、`check:works-dist`と生成物を検査する。
6. verification/status/dailyを整え、最終審査とmerge前審査を両CLIで通してからcommit/PR・mergeへ進む。各回の実CLI・実モデルID・実行日時・対象hash・結果を記録する。外部送信は計画・原稿・検証記録・変更差分に限り、個人情報と秘密情報を除外する。
7. Pages成功後、本番一覧・詳細・書評相互リンク・共有画像・HTMLが参照する最適化画像を確認する。

## Risks And Guards

- 既存slug/画像や基準branchが変わった場合は停止し、最新基準で計画と固定件数を更新して再審査する。
- 研究の外食条件と家庭での1分版を同一視しない。短縮版未検証・中止条件を残す。
- preview、レビュー、CI、Pagesのどれかが失敗したら次の工程へ進まない。レビューに送る資料は計画・原稿・検証記録・差分に限定し、個人情報・秘密情報がないことを送信前に確認する。

## Verification

- `npm run works:import -- <absolute site-work.json> --dry-run` と通常import、`npm run works:preview`
- `npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist`
- desktop/mobile実画面、build出力URL/画像、本番配信HTMLと画像の実体

## Approval

- approver: ユーザー（本依頼と継続承認）
- status: approved
- note: 2026-12-27の新規1件限定。制作物の再生成・修正、別作、SNS投稿を含まない。
