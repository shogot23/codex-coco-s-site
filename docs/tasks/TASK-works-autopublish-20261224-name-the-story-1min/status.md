# Status

- 更新日: 2026-12-24 JST
- 状態: 改訂版を取り込み、ローカル検証と実装差分の最終レビューを通過。commit、PR、Pages本番確認は未完了。
- branch/base: `codex/publish-name-the-story-1min-20261224` / `6cbe0872af0444cd87087da366d98142e6ea34cc`

## 完了した工程

- 改訂package `inbox/work/2026-12-24_1548_name-the-story-1min` の7点をreader jobのdelivery.jsonと照合し、SHA-256が全件一致。receiptの`cmp:true`、履歴52件目を確認。
- 前回の未公開Markdown/PNGは自分が隔離worktreeで生成した2ファイルと照合後、worktree外へ退避。改訂PNGを絶対パス指定のsite-work.jsonからdry-run・通常importし、生成PNGのbyte一致と`published:false`を確認した。
- PC 1440×900 / mobile 390×844のプレビューで、一覧・詳細・画像・手順・レビューとギャラリーへの導線・研究限界を確認。mobileのdocument widthは390px、横overflowなし。draft previewのrobotsは`noindex, nofollow`。
- 公開切替後、Markdownの差分が`published:false`→`true`の1行だけであることをbaselineと比較。固定件数テストの差分はテスト名と期待値の46→47だけ。
- `npm run test:works`: 35/35 pass。
- `npm run verify:frontend`: sandbox内の最初の実行はPlaywright webServerのlocalhost bindでEPERM。listen許可付きの再実行はlint・typecheck（0 errors/warnings/hints）・build・E2Eが成功し、163 passed / 7 skipped。
- `npm run check:works-dist`と`git diff --check`が成功。生成HTMLに対象detailと一覧cardがあり、robotsのnoindexはない。canonical、reviewリンク、sitemap、OG/Twitterの1080.webpと画面内480.webpを確認。
- 最終実装レビュー: OpenCode/Z.ai GLM-5.4は同一target hashでpass、issues 0。Claude CLI/GLM-5.3 arch→diffは両方`ok:true`、blocking 0。advisoryは空行の既存書式だけで、変更範囲外のため対応しなかった。詳細はverification.md。

## PlanGateレビュー

- OpenCode/Z.ai GLM-5.4: 改訂package反映後のtarget hash `8a6afd73d32899b55248ab614dd2930d7df9f79f933e58d419e5e59b4e99cd09`、`review_received`、verdict pass、blocking/advisory 0。
- Claude CLI / GLM-5.3: archとdiffが`ok:true`、blocking 0。archのadvisory 3件、diffのadvisory 4件をverification.mdで採否記録する。指定モデルを確認し、レビューpacketは計画ファイルと記事/testの5ファイルに固定。
- ローカル実施方針: origin/mainのSHAをcommit・PR・merge各ゲートで再fetchして照合する。テスト失敗はverification.mdへ原因と再実行結果を記録する。packet外記録のsecret/PII確認は確認時刻とSHAをローカル記録する。各指摘の実測結果とその他のadvisory dispositionはverification.mdに記載。

## 残るゲート

1. レビューpacket SHAと差分が同一のまま、origin/mainのbase SHAをcommit直前に再確認してcommit・PRへ進む。
2. PR・merge各ゲートでorigin/mainとpacket SHAを再確認する。CI成功とmerge可能状態を確認し、squash mergeする。
3. Pagesの一覧・詳細・書評相互リンク・配信画像・HTML参照を確認し、statusとdailyをcloseout PRで追記する。
