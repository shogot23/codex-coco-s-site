# Status

- 作業日: 2026-12-14
- 状態: 最新main上のローカルレビュー・検証・プレビューが完了。PR、CI、merge、Pages、本番URLの確認はこれから。
- branch: `codex/works-pencil-in-a-break-2min-20261212`
- 現在のbase: `66a9e323806b620c9f3fd4d8208391b947b05c3d`。#238のmerge後にff-onlyで同期。今回の本文・画像はbyte不変で、先行PRの差分は変更していない。
- 対象: `pencil-in-a-break-2min` のMarkdownと納品PNG。Markdownはプレビュー後に `published:true` へ変更。PNGはinboxとサイトassetsが1080×1350・同一SHA (`99424d4bcfca7292d6c8643f5acf7608440528a206518e71feaf945b64f5c9ef`) で、`cmp`も通過した。
- 固定件数テスト: 旧baseでは実数42・期待値41で失敗し、他34件は通過。#238のmerge後、最新mainの期待値42に対し実数43で対象テストだけが失敗し、他34件が通過した。承認済み条件成立後、今回の差分はテスト名と期待値の2行だけを42→43に更新し、`npm run test:works` は35/35通過。条件付き項目のチェック欄は書き換えず、実行記録を完了根拠とする。
- プレビュー: 最新baseでも標準ポート4327を使用し、デスクトップ1365×900とモバイル390×844で一覧43件、対象詳細、手順、画像、出典、書評との往復リンクを確認。プレビューは`noindex,nofollow`、モバイル横はみ出しなし、画像ロード済み。サーバーは検証後に停止した。
- 検証: 最新base上の `npm run verify:frontend` はlint・typecheck（65ファイル、診断0）・build・Playwright（155 passed、7 skipped）が通過。最初のsandbox実行はPlaywrightが127.0.0.1:4321でEPERMとなったが、待受なしを確認後、loopbackを許可して同コマンドを再実行。`npm run check:works-dist`も通過し、下書き除外を確認した。
- 公開ビルドの実物: `dist/works/pencil-in-a-break-2min/index.html` が1ページ生成され、記事見出し、書評リンク、canonical `/works/pencil-in-a-break-2min/` がある。公開HTMLにnoindexはなく、OG/Twitter画像は1080.webp、本文画像のsrcsetは480.webpと1080.webp。生成サイズはそれぞれ99,164 bytes / 382,372 bytes。`published:true`反映後にbuildと `check:works-dist` を実行済み。
- GLM-5.4（本文・サイトの先行レビュー）: 送信許可済みの限定テキストパケットSHA `5b11346b35ce6db3df2a661560ba326e96911939706d6b2b699ad37d1baf7d4f`、Z.AI Coding Plan `glm-5.4`、`review_received` / `pass`、blocking 0。初回300秒timeout後、残存processなしを確認し、一時コピー540秒上限で同一対象を1回だけ再試行して成立。本文・画像はその後も不変。
- Claude GLM-5.3（本文・サイトの先行レビュー）: `arch` / `diff` ともactual model `glm-5.3`、`ok:true`、blocking 0。任意の本文スタイルadvisoryは未適用。
- GLM-5.4（42→43条件差分）: 承認済み限定パケットSHA `8740f3ab4ee250fb516422c36796f5d1efb771a0262947b27bba1a15e8988210`。OpenCode 2.4.2 / `zai-coding-plan/glm-5.4`、session `ses_d8e519393ffeZ5CpJ0sEDr1R3u`、`review_received` / `pass`、blocking 0。本文・PNGは送信せず、レビュー側のそれらに関するunverifiedはローカルのSHA/byte検査で補った。
- Claude GLM-5.3（42→43条件差分）: CLI actual `glm-5.3`、phase `diff`、exit 0、structured output `ok:true`、blocking 0。1件のadvisoryはこの差分が増やした問題ではない既存の固定件数維持コストで、今回の承認範囲外のため追加変更しない。最初の応答はphase=cross-checkで不一致のため未採用、phaseを明示した2回目の結果を採用。
- 未完了: PR作成前に最新base・件数・差分一致を再確認し、PRに `codex` / `codex-automation` labelsを付ける。CI成功とmerge可能状態を確認してsquash merge後、Pages成功をmerge SHAと照合する。公開一覧・詳細・書評往復リンク、OG/Twitter画像、480/1080 WebPの実URLと配信バイトを確認してから完了にする。
