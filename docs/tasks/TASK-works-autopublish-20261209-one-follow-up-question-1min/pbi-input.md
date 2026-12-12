# PBI Input

## Task

- task-id: TASK-works-autopublish-20261209-one-follow-up-question-1min
- title: 「話の続きを聞く1分」をサイトで公開する
- owner: gpt-6-luna（サイト工程のwriter）
- date: 2026-12-09

## Request Summary

- 依頼の要約: 今回の定期制作で新たに完成し、制作レビューと納品検証を通過した『最強のコミュ力のつくりかた』の1件だけを、読書 with Coco のWorksへ取り込み、公開確認まで行う。
- 背景: 同じチャットでユーザーが継続承認している定期制作後のサイト工程と「公開まで最後まで実施してください」「作業再開してください」の範囲に基づく。公開はこの1件に限る。

## Goal

- 達成したいこと: slug one-follow-up-question-1min、relatedReview saikyo-no-komyuryoku-no-tsukurikata のワークを、下書きプレビューと必須検証の後にGitHub Pagesで公開する。
- 完了条件: 関連レビューとの相互リンク、PC・モバイルの一覧/詳細、本文・画像・出典表示、Pagesの公開URLと画像を確認する。公開前にClaude review gateを通し、PR経由でmainへ反映する。

## Scope

- 含める:
  - src/content/works/one-follow-up-question-1min.md と src/assets/works/one-follow-up-question-1min.png の追加。
  - docs/tasks/TASK-works-autopublish-20261209-one-follow-up-question-1min/ のPlanGateと完了記録。
  - 本日のdaily/worklogへのサイト工程の記録。
  - 固定件数失敗が対象1件の追加による40件期待/41件実測だけの場合、観測記録、追補PlanGate・Claudeレビュー、条件付きで承認された2行修正。
- 含めない: 他の納品物・既存ワーク・既存レビューの改変、画像の再生成、SNS投稿、元作業ツリーの変更、デザイン/UI全体の改修、固定件数テストの無断修正。

## Constraints

- 既存運用との整合: docs/works-publishing.md、docs/parallel-dev-config.md、ブランド3文書に従う。publish/dev-criticalとして扱い、Claude review gate、npm run test:works、npm run verify:frontend、npm run check:works-distを実行する。
- 納期 / 優先度: 今回の定期制作1件。slugと関連レビューIDは固定する。
- 触ってよいファイルや領域: 上記2成果物、今回のPlanGate/status/daily。固定件数40→41の条件が成立した場合に限り、追補PlanGate・Claudeレビュー後にscripts/work-import.test.mjsのテスト名とassertの2行を修正する。元repoのdirtyなmainと他worktreeは触らない。

## References

- 関連ドキュメント: AGENTS.md、docs/parallel-dev-config.md、docs/works-publishing.md、docs/brand/reading-with-coco-brand-strategy.md、docs/brand/reading-with-coco-content-guidelines.md、docs/brand/reading-with-coco-ai-operations.md。
- 納品: /Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-12-09_2212_one-follow-up-question-1min/
- 納品記録: /Users/shogo/Projects/coco-book-infographic-studio/jobs/20261207-Coco修復ワーク-01a2502b/task-record/approved-review/delivery-manifest.json
- 制作記録: 上記jobのapproved-review/final-gate/、approved-review/claude-arch/、approved-review/image-check/、claude-preflight記録。

## Notes

- 領域固有メモ: manifestの7ファイルは納品先とSHA一致を再確認済み。画像は1080×1350、SHA-256 9e7c514b2f600324049e3ecc63f0650fe334a980183387e3668573c48b74b4fc。納品site-work.jsonはpublished:false。inbox/work/history.jsonは制作の履歴を数える（45件）一方、test:worksはsrc/content/works/*.mdを数える（40件）。別の集合なので、件数の差を固定期待値の判断に混ぜない。
- 本の原典: Huang et al., DOI 10.1037/pspi0000097 の原典掲載版で確認された研究1・2Aおよび質問分類の範囲に限る。訂正は DOI 10.1037/pspi0000491。今回の1分短縮版自体は未検証と明記する。
- 承認記録: 2026-12-11、ユーザーは今回の公開計画3点、公開用Markdown、検証結果、固定件数テストの最小差分・追補計画をClaude CLI経由のZ.AI GLM-5.3に送信する範囲を承認した。対象はこの1件のみであり、他の資料・モデル・送信先へ広げない。
- 固定件数の条件付き承認: scripts/work-import.test.mjsの固定件数検査が期待40件/実測41件となり、その不一致だけが失敗原因と確認できた場合に限る。追補PlanGateを作成してClaudeレビューを通し、テスト名の40→41とassertの40→41の2行だけを更新する。他の失敗なら進まず親へ報告する。
- 未確定事項: 現在の3点PlanGateはClaude review gateと親の計画確認前である。PlanGateのレビューと計画承認が完了するまで成果物の取り込み・変更を始めない。
