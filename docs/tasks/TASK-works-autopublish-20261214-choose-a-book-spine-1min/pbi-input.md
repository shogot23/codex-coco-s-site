# PBI Input

## Task

- task-id: TASK-works-autopublish-20261214-choose-a-book-spine-1min
- title: 『積読こそが完全な読書術である』「背表紙を選ぶ1分」を掲載
- owner: gpt-6-luna / max（サイト工程の単一writer）
- date: 2026-12-14

## Request Summary

- 依頼の要約: 今回新規制作した `choose-a-book-spine-1min` 1件を、検証済み納品からサイトへ掲載し、本番ページと画像まで確認する。
- 背景: ユーザーは自動化の更新後に完成した新規1件について、取り込み、PR、CI合格後のsquash merge、Pages公開確認までの継続を承認している。既存のinbox成果物を遡って公開しない。

## Goal

- 達成したいこと: 「背表紙を選ぶ1分」を公開済みレビュー `tsundoku-dokushojutsu` に結び、サイトで公開する。
- 完了条件: 取り込み、下書きプレビュー、著者本人の目線と本・研究の根拠確認、検証、Claude CLI GLM-5.3とOpenCode GLM-5.4のレビュー、PR、CI、squash merge、Pagesの成功を経て、公開一覧・詳細・書評との相互リンク・共有画像・最適化画像を実URLで確認する。
- 対象: `<local path>` の今回新規制作した1件のみ。

## Scope

- 含める:
  - `src/content/works/choose-a-book-spine-1min.md`
  - `src/assets/works/choose-a-book-spine-1min.png`
  - このtask directory内のPlanGate、status、日次記録
  - 上記1件の公開に必要なPR・CI・Pages確認
- 含めない:
  - 別の納品物や既存ワークの公開・改訂、共有UIの変更、SNS投稿
  - 元のdirty checkout、既存worktree、他の未追跡ファイルの変更
  - 固定件数テストなど対象外ファイルの変更。テストが失敗した場合は理由を記録して停止する
  - 制作原本、画像本体、キャラクター正本、個人情報、既存作業の外部レビュー送信

## Constraints

- 既存運用との整合: `AGENTS.md`、`docs/parallel-dev-config.md`、`docs/works-publishing.md`、ブランド3文書と必須skillを使う。publish/dev-criticalとして扱う。
- 承認根拠: ユーザーはタスク更新後に「では実施してください」と指示し、この回の取り込み、PR、CI合格後のsquash merge、Pages確認まで継続承認した。また「今回の両レビューを許可」と明示した。送信できるのは今回限りの公開予定原稿、出典、画像文字起こし、検証結果、掲載計画と差分をClaude CLI GLM-5.3およびOpenCode Z.AI Coding Plan GLM-5.4へ送る場合に限る。
- 外部レビューの除外: キャラクター正本、PNG本体、個人情報、今回と無関係な既存作業は送信しない。X・Instagram投稿、再委任、画像生成、遡及公開はしない。
- 作業基点: fetch確認済み `origin/main` `66d0eba192e98c3b0bde174a01cce532dd80d923`。
- 作業場所: `<local path>`、branch `codex/publish-choose-a-book-spine-1min`。元checkoutは読み取りのみ。

## References

- 納品フォルダ: `<local path>`
- 納品manifest: `<local path>`
- 公開レビュー: `src/content/reviews/tsundoku-dokushojutsu.md`（title: `積読こそが完全な読書術である`）
- 運用: `AGENTS.md`、`docs/parallel-dev-config.md`、`docs/works-publishing.md`、`docs/brand/`の3文書、`docs/process/lightweight-plangate.md`
- レビューskill: `<local path>`、`<local path>`、`<local path>`

## Notes

- 納品manifestの7点は記載SHA-256と一致した。画像SHA-256は `f6b1fc68f6433174db50b61afbd996ee41693ba49a228131af67261874ec9df3`。
- 研究原典はBains et al., PMID 40823901。制作記録は全文確認済みとする一方、本の全文と本人の読んだ版は未確認。読者向け文面では確認できない主張を加えない。
- 読者の困りごと、関心の地図という見方、変化を保証しない余地、手前に置く・休む・相談する・終える選択が本文と問いにあるか確認する。
