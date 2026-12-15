# 固定件数テストの補足計画

- 2026-12-15: `npm run test:works` は35件中34件成功。唯一の失敗は `scripts/work-import.test.mjs:188,190` の期待43件に対する実44件（新規ワーク1件追加）だった。
- ユーザーは「件数だけが原因で失敗した場合に限り、テスト名と期待値の2行を43→44に更新してよいか」という確認に「2行の更新を許可して公開まで続行」と回答した。この条件付き承認を根拠にする。
- 対象は同テストの名前と `assert.equal(names.length, 43)` の期待値の2行だけ。全Markdownを走査するループと文章検査は維持する。元のPlanGate 3点は変更しない。
- 2行の差分をClaude GLM-5.3とOpenCode GLM-5.4で審査し、`npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist` を再実行する。別の失敗があれば停止する。
