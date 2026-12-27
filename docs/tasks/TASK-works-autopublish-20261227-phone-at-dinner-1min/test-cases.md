# Test Cases

## Task

- task-id: TASK-works-autopublish-20261227-phone-at-dinner-1min
- related plan: `plan.md`

## Must Check

- [x] inbox納品7点のSHAがtask-record/delivery.jsonと一致し、記録上のcmp=trueを確認する。count=54はhistory.jsonの履歴総件数で、7ファイル数や公開ワーク数ではない。
- [x] slugと画像に衝突がなく、書名・公開レビュー・分類・出典・本文手順が一致する。
- [x] dry-run成功後に通常importし、取り込み直後は`published:false`。
- [x] previewでdesktop/mobileの一覧・詳細・画像・手順・出典・書評へのリンクを確認する。
- [x] 悩み→問い→変化の余地→選べる一歩が一貫し、休む/相談/終える選択と安全条件がある。
- [x] 本文は本人視点で、AI調査事情/第三者視点を含まず、研究条件と短縮版の限界を区別する。
- [x] 実装直前に公開work Markdownの実数とテスト固定値を照合する。基準が48なら今回分だけ49へ更新し、公開対象だけtrue。
- [ ] PR差分に対象外ファイルがなく、merge後にPages上の一覧/詳細/書評相互リンク/共有画像を確認する。

## Command Checks

- [x] `npm run test:works`
- [x] `npm run verify:frontend`
- [x] `npm run check:works-dist`
- [x] 計画レビューはClaude CLI/GLM-5.3とOpenCode/GLM-5.4で成立し、blockingなし。対象hashと実モデルをverification.mdに記録する。
- [x] 最終レビューpairはClaude CLI/GLM-5.3とOpenCode/GLM-5.4でtarget `d7b0b7db807c604e4a1e52e0395a488aa9e32fbf5bbd811769cd1ca1833ab8a0`を審査し、blockingなしでpassした。以後、差分を変えた場合は同じgateを再通過するまでcommit/PRへ進まない。
- [ ] PR作成後、green CIを確認してからmerge前レビューを両CLIで実施し、実モデル・日時・PR-head hash・結果を記録する。両方passするまでmergeしない。

## Manual Checks

- [x] 1080×1350 PNGの実体/hash/表示と最適化画像を照合する。
- [x] desktopと390px相当mobileで本文・図解・CTA/書評リンクが読める。
- [x] build outputで対象URL、OG/shared image、noindex不在、関連リンクを確認する。

## Out Of Scope

- SNS投稿、作品の再制作、他作品の編集や公開、既存の未追跡変更の取り込み。
