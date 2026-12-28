# Test Cases

## Task

- task-id: TASK-works-autopublish-20261227-phone-at-dinner-1min
- related plan: `plan.md`

## Must Check

- [x] inbox納品7点のSHAがtask-record/delivery.jsonと一致し、記録上のcmp=trueを確認する。count=54はhistory.jsonの履歴総件数で、7ファイル数や公開ワーク数ではない。
- [x] slugと画像に衝突がなく、書名・公開レビュー・分類・出典・本文手順が一致する。
- [x] #245 merge前の初回import直後に`published:false`を確認済み。再開時は再import・再生成をしない。
- [x] 最新PlanGate pair通過後、対象workだけ`published:false`に戻し、本文・画像が納品物と一致することを確認してからPC/mobile previewを実施する。preview pass後に対象だけtrueへ戻す。
- [x] 最新base `5001b07110539d3f8cbf6b6daeb5ab1b4372668a` に同期したbranchで、previewのdesktop/mobile一覧・詳細・画像・手順・出典・ワーク→書評と書評→ワークの両方向リンクを再確認する。
- [x] 悩み→問い→変化の余地→選べる一歩が一貫し、休む/相談/終える選択と安全条件がある。
- [x] 本文は本人視点で、AI調査事情/第三者視点を含まず、研究条件と短縮版の限界を区別する。
- [x] PlanGate、status、`inbox/daily/2026-12-27.md`を今回のtaskと進行状態に合わせて記録し、公開文に内部パスや制作事情がないことを確認する。
- [x] 最新baseで公開work Markdownの実数49件とテスト固定値49を照合する。今回の追加分だけ期待値を50へ更新し、公開対象だけtrueにする。
- [ ] Pages確認後に`inbox/daily/2026-12-28.md`を記録し、verification/status/test casesを公開完了へ更新する。これらの記録は保持worktreeに留めてPR差分へ加えない。
- [ ] PR差分に対象外ファイルがなく、merge後にPages上の一覧/詳細/書評相互リンク/共有画像を確認する。

## Command Checks

- [x] `origin/main` `5001b07110539d3f8cbf6b6daeb5ab1b4372668a`を基準にした今回のbranchで、`npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist`を実行する。
- [x] #245 merge後のPlanGate（49→50件）はClaude CLI/GLM-5.3とOpenCode/GLM-5.4でpass、blocking 0。詳細証跡はPR差分外に保存。
- [ ] 旧最終レビューpair target `d7b0b7db807c604e4a1e52e0395a488aa9e32fbf5bbd811769cd1ca1833ab8a0` はbase `37ed149331a4245c177108597ded261995669aa5` 用。#245反映後のbase `5001b07110539d3f8cbf6b6daeb5ab1b4372668a` に同期した現在差分は、両CLIの最終レビューを再通過するまでcommit/PRへ進まない。
- [ ] PR作成後、CIがgreenになったことを確認してmerge前レビューを両CLIで実施し、実モデル・日時・PR-head hash・結果を記録する。両方passするまでsquash mergeしない。

## Manual Checks

- [x] 1080×1350 PNGの実体/hash/表示を照合する。
- [x] 最新baseで`works:preview`を使いdesktop/mobileの本文・図解・CTA・ワーク→書評リンクを確認する。
- [x] 公開書評ページから今回のworkへ戻るリンクが生成されることを確認する。
- [x] 最新baseのbuild outputで対象URL、OG/shared image、noindex不在、関連リンクを確認する。

## Out Of Scope

- SNS投稿、作品の再制作、他作品の編集や公開、既存の未追跡変更の取り込み。
