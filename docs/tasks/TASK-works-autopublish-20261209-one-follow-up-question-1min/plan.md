# Plan

## Task

- task-id: TASK-works-autopublish-20261209-one-follow-up-question-1min
- related pbi: docs/tasks/TASK-works-autopublish-20261209-one-follow-up-question-1min/pbi-input.md

## Intent

- 何を変えるか: 『最強のコミュ力のつくりかた』の「話の続きを聞く1分」を既存Worksの構成に沿って追加し、プレビュー確認後にこのワークだけを公開する。
- なぜ今やるか: 今回の定期制作で完成した新規1件についてのみ、ユーザーが制作後のサイト公開工程を継続承認しているため。

## Design Intent

- Visual thesis: 既存Works詳細の読み順と余白を保ち、承認済みの4:5画像を本・ココちゃん・「相手の話を一つ拾う」という学びが一目でつながる入口として見せる。共通UIは変更しない。
- Content plan: 読者の「気の利いた返事を考えているうちに話が残らない」という困りごとから始める。相手が話したことを一つ拾い、続きを尋ねる一問を用意し、実際に尋ねる・耳を傾ける・休むから選べる内容にする。本との着想と日常向けの翻案、研究の範囲、短縮版未検証を明示する。
- Interaction thesis: 一覧から詳細へ移動し、画像と番号付き手順を見ながら一問を考えられる。実行を強制せず、読者が休む・ここで終える選択肢を持てる。詳細ページから関連レビューへ進み、レビューからもワークへ戻れることを確認する。

## Scope Declaration

- 変更対象ファイル:
  - src/content/works/one-follow-up-question-1min.md（importで作成）
  - src/assets/works/one-follow-up-question-1min.png（納品画像をそのままimport）
  - 本タスクのpbi-input.md、plan.md、test-cases.md、status.md、daily/worklog記録
- 変更しないもの: 元repoのdirtyなmain、他のworktree、既存レビュー、既存ワーク、共通UI、生成画像、SNS。固定件数テストは失敗の具体的証拠が出た場合も自動修正しない。
- 条件付き範囲: npm run test:worksが期待40件/実測41件の固定件数検査だけを理由に失敗した場合は、そこで停止し、テスト名・期待値・実測値・ログを記録して追補PlanGateを作る。親へ観測結果を知らせる。ユーザーの2026-12-11条件付き承認は、追補PlanGateとClaudeレビューの後にscripts/work-import.test.mjsのテスト名を40→41、assert.equal(names.length, 40)を41へ変える2行だけに限る。修正後はtest:worksを再実行し、全件合格後にpreview工程から再開する。他の失敗・実測件数の違いがあれば修正せず親へ報告する。

## Parallel Work Check

- [ ] P1: 同時に進めるべき独立タスクが2つ以上ある
- [ ] P2: 各タスクの対象（ファイル・調査範囲）が完全に分離されている
- [ ] P3: 順序に依存がない（どちらが先でも成立する）

単独writerで統合・取り込み・確認を行う。

## Implementation Steps

1. Claude review gateで本PlanGateのarch reviewとdiff reviewを実施する。blockingがなく、親がスコープ・計画を確認するまでサイト成果物を変更しない。
2. 納品manifest、7ファイルのSHA、画像寸法、書誌・レビュー参照・既存slug/画像との衝突を再確認し、works:import --dry-runを実行する。
3. 通常importでpublished:falseの下書きを作成し、直後にnpm run test:worksを実行する。固定件数不一致のみの失敗なら追補PlanGateへ戻る。合格後にnpm run works:previewを起動し、PC・mobile viewportで一覧、詳細、画像、手順、出典、関連レビューへの導線を目視する。プレビューはlocalhost限定とし、既存の別プロセスがあれば停止せず所有者を確認する。
4. すべて合格後、対象Markdownのpublishedだけをtrueへ変更し、公開文とリンクを再確認する。
5. published変更後にClaude review gateを通し、npm run test:works、npm run verify:frontend、npm run check:works-distを再実行する。固定件数の失敗があれば上記の段階停止に従う。distで記事・一覧・関連レビューリンク・画像参照を確認する。
6. diffと検証結果を確認し、Claude review gate後にcommit/push/PRを作る。ラベルcodex、codex-automationが利用可能なら付ける。PRのhead CI、mergeable、差分、Claudeレビューを確認してsquash mergeする。
7. merge SHAでPagesの成功を確認する。公開一覧・詳細・関連レビューとの相互リンク、OG/共有画像、HTMLが参照する画像とdistのbyte一致を検証し、画像SHAも記録する。隔離branchを整理し、statusとdaily/worklogを更新する。

## Risks And Guards

- 想定リスク: inboxとサイト原稿の不一致、既存slug/画像との衝突、固定件数テスト、プレビュー表示やリンク不成立、公開文が制作済み根拠を越えること。
- 回避策: manifestのbyte一致、dry-run、下書きpreviewで検出する。原稿は承認済み納品内容に沿わせ、短縮版未検証・研究の限定を維持する。不一致や失敗時は次工程へ進まない。
- scope外に見つけた事項の扱い: 変更せず記録して親へ報告する。固定件数修正は条件に合う場合だけ、追加の追補PlanGateとClaudeレビュー後に2行を修正する。
- 外部レビュー: ユーザーは2026-12-11に、この1件のPlanGate 3点、公開用Markdown、検証結果、固定件数テストの最小差分・追補計画をClaude Code CLI経由のZ.AI GLM-5.3へ送信する範囲を承認した。各資料は作成時にSHAと送信範囲を親へ示し、承認された対象のみ送る。

## Verification

- 実行するコマンド:
  - npm run works:import -- /Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-12-09_2212_one-follow-up-question-1min/site-work.json --dry-run
  - npm run works:import -- /Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-12-09_2212_one-follow-up-question-1min/site-work.json
  - npm run works:preview
  - npm run test:works
  - npm run verify:frontend
  - npm run check:works-dist
- 追加確認: dirty元worktreeを不変に保つ。プレビューでPC/mobileの一覧・詳細・画像・手順・出典・関連レビューを確認する。distと公開後の相互リンク、共有画像、HTML参照画像のbyte一致とSHAを調べる。GitHub CI、Pages、公開URLを確認する。

## Approval

- approver: ユーザー（親エージェント経由）
- reviewer: Claude Code CLI / GLM-5.3（arch、diff）; 親がスコープ・結果を照合
- status: draft
- note: ユーザーは今回の新規1件に限るサイト工程を継続承認済み。2026-12-11には指定資料のZ.AI GLM-5.3送信も承認済み。Claude review gateと親のPlanGate確認が揃うまで実装しない。
