# Plan

## Task

- task-id: `TASK-works-autopublish-20261230-two-tones-1min`
- related PBI: `pbi-input.md`
- classification: `publish/dev-critical`
- base: latest `origin/main` verified as `7fe34c82ad3d3011e04945958b2cc111ad86278d`
- branch: `codex/works-autopublish-20261230-two-tones-1min`
- task-record scope: required by `docs/process/lightweight-plangate.md` sections 2-3 and the user's site-stage instructions (PBI, plan, test cases, implementation status and same-day worklog).

## Intent

- 何を変えるか: 新規work slug `two-tones-1min` の記事・画像を追加し、全作品の固定件数テストを51件から52件へ更新する。PlanGateと実施証跡を同じtask directoryに残す。
- なぜ今やるか: 今回新規制作された納品7点は制作レビューとbyte一致確認まで完了しており、継続承認の範囲内にある。
- visual thesis: 納品画像をページの主画像にし、短い返事に迷う場面から二つの読み方、保留できる余白へ視線を導く。既存レイアウトをそのまま使う。
- content plan: 同僚の「了解。」を冷たいと感じる不安から、『私が間違っているかもしれない』の「自分が正しい」という前提を見直す問いへつなぐ。同じ文を怒った声と穏やかな声で読む短縮ワークを置き、相手の本当の気持ちは断定しない。休む・相談する・終える選択を残す。
- interaction thesis: 一覧から詳細へ進み、画像、3手順、研究と短縮版の差、出典、本の書評リンクを確認できる。読者は声色を保留する、休む、相談する、ここで終えるを選べる。

## Scope Declaration

- 変更対象:
  - `src/content/works/two-tones-1min.md`
  - `src/assets/works/two-tones-1min.png`
  - `scripts/work-import.test.mjs` の固定件数テスト名と期待値 `51` → `52` のみ
  - `docs/tasks/TASK-works-autopublish-20261230-two-tones-1min/` のPBI、計画、テストケース、入力確認、レビュー/検証証跡、状態、当日worklog
- task-recordはrepoのPlanGate規約と依頼で必要な実施証跡に限る。
- 変更しないもの: 元のdirty checkout、制作job/inbox成果物/history、既存のwork/review/gallery、UI・依存・設定、別作品、SNS。
- slug衝突: 2026-12-30の最新mainで `src/content/works/two-tones-1min.md` と `src/assets/works/two-tones-1min.png` は未存在。
- 書評: `src/content/reviews/watashi-ga-machigatteru-kamosirenai.md` は公開済み、`title` と `bookTitle` はともに `私が間違っているかもしれない`。
- 固定件数: latest main の `scripts/work-import.test.mjs` は51件を期待している。新規1件の取り込み後に52件となる。
- 入力PNG: SHA-256 `2fe7e179eb1bf61bd283fc052d44a786fd5551825b028b93efb426ed5127da19`、1080×1350。納品7点と制作側のcmp/SHA記録を再確認する。

## Implementation Steps

1. PlanGateをClaude glm-5.3とOpenCode GLM-5.4で審査し、両方で成立・blocking 0を確認する。レビュー送信対象は公開範囲の計画・原稿・差分に絞る。
2. 7点の入力と書評・taxonomy・文章を照合する。`works:import --dry-run` 成功後に同じJSONを通常importし、`published:false`、画像の寸法/byte一致、専用限定表現検査を確認する。
3. まず `npm run test:works-preview` を実行する（専用configがpreview serverを起動し、既存テストをdesktop/mobileで実行）。終了後に `npm run works:preview` でPCと360px相当の表示を目視する。4つの読者導線、本との相互リンク、本人目線を確認し、本の着想と日常向け翻案、メール実験と今回の短縮版を読者向けに明確に分ける。AIの調査事情・第三者レビュー視点・読了や体験の推測がないこと、研究限界と終了選択も確認する。
4. 問題がなければ対象Markdownの `published` だけをtrueにし、固定件数テストを52件へ更新する。
5. `npm run test:works` → `npm run verify:frontend` → `npm run check:works-dist` を順に実行。生成された公開HTMLと画像出力を確認し、Claude/GLMの最終差分レビューを通す。
6. 差分を再確認してcommit/push/PR。CI成功、merge可能状態、想定ファイルのみであることを確認し、merge前レビュー後にsquash mergeする。
7. Pages成功後、公開一覧・詳細・書評との相互リンク・共有画像・HTML参照の最適化画像を確認し、statusと当日worklogを更新する。

## Risks And Guards

- 既存slug/画像、taxonomy、本タイトル、出典・文章、固定件数の不一致: import dry-runと専用テストで確認する。
- 研究結果を短縮版へ転用する誤解: 研究対象/手順との差、未検証、対象範囲と中止目安を保つ。
- 本の着想を著者の方法として誤って読ませるリスク: 本から受け取った問いと日常向けの翻案を分け、研究のメール実験と今回の内心で読む短縮版の対象・手順・未検証を明示する。AIの調査事情、第三者レビューの目線、読了/体験の推測を公開文へ入れない。
- 下書きの見落とし: preview前は `published:false` を確認し、公開段階で対象だけを `true` にする。
- 外部レビューへの範囲外資料送信: secrets、個人情報、ローカルパス、制作jobの非公開情報を除外し、送信対象hashを記録する。
- commit/PRに作業証跡を余分に含めるリスク: このタスクに必要なPlanGate・入力確認・レビュー要約・status・当日worklogだけを残す。commit前にsecrets、個人情報、絶対ローカルパス、raw CLI envelopeがないことを確認する。
- collision、preview、test、review、CI、deploy、公開確認のいずれかが失敗したら次へ進まず、状態と再開地点を記録する。

## Verification

- 入力7点のSHAと画像の `sips` 寸法確認、取り込み画像 `cmp`。
- `npm run works:import -- <absolute-site-work.json> --dry-run`
- `npm run works:import -- <absolute-site-work.json>`
- `npm run works:preview` PC/mobile目視
- `npm run test:works-preview` desktop/mobile E2E（preview server終了後に実行）
- `npm run test:works`
- `npm run verify:frontend`
- `npm run check:works-dist`
- Claude/GLMの計画・最終差分・PR前/merge前レビュー、PR checks、Pagesと本番URL/画像確認。

## Approval

- approver: ユーザー。今回の依頼でサイト工程まで実施し、制作成功後の新規成果物に関する継続承認を使うよう明示済み。
- status: approved
- review recipients: Claude CLI `glm-5.3` と OpenCode `GLM-5.4`。計画・原稿・検証記録・このサイト差分のみ。秘密・個人情報・ローカルパスを除き、対象SHAと日時を各レビュー記録に残す。

## Revision Log

- rev.1: GLM-5.4のPlanGateレビューは対象hash `8f180677b075020de5abdcf50de8dcb1b5827b34bd07cf0b387544efa5b1a58e` で成立、pass、blocking 0。Low advisory 3件を受け、本/翻案と研究/短縮版の分け方、公開コピーの禁止表現を計画と確認項目に明記した。入力と後続プレビュー/テスト/公開証跡についての未確認事項は、各工程の必須ゲートで確認する。
- rev.2: GLM-5.4の再審査は対象hash `4ddd17d318342954e34423fa201229c845281d8711cb6dd1b19058dd784c9f08` で成立、pass、blocking 0。mobile一覧/詳細の具体確認を追加。`question`の一人称に関するLow advisoryは、固定仕様とverificationに「本人の問い」として記録され、制作時の最終レビュー対象でもあることを確認。サイト段階では凍結済みの質問文を変更せず、読者への内省用の問いとして表示する。PlanGate/task記録の必要性をrepo規約で根拠付け、commit前の証跡スクラブを追加した。
- rev.3: GLM-5.4の審査は対象hash `6ff8354d5044e1cf4728798f20356024e86f0c2415d64f7e4f3b599190b0d198` で成立、pass、blocking 0。`npm run test:works-preview` をPlanGateと確認項目へ追加し、次の工程でClaude CLI glm-5.3のPlanGate審査を実施・記録する。
