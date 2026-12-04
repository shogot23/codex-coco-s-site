# Plan

## Task

- task-id: TASK-works-autopublish-20261130-place-name-question-2min
- related pbi: pbi-input.md
- classification: publish/dev-critical
- base: origin/main / 455f7a0edf340bf6c9c66abb79039f1b901b383e
- worktree: /private/tmp/coco-site-place-name-question-2min
- branch: codex/publish-place-name-question-2min

## Intent

- visual thesis: 既存ワーク詳細の静かな読みやすさを保ち、橋と森の図解を文章の問いに添える。UI変更はしない。
- content plan: 通り過ぎる町への悩み、本の読後の問い、橋・道の由来を問う行動、調べる・後で聞く・休む・終える選択へつなぐ。
- interaction thesis: 一覧から詳細へ進み、手順・出典を読み、関連レビューと往復できる。問いが浮かばない場合も休止・終了を選べる。
- 対象は11/30に新規完成したplace-name-question-2min 1件のみ。正本入力・画像・制作記録は読み取り専用。書名・review ID・画像SHAを維持する。
- 初回base 1972e4fa4b82bbec44caad5920fa02ea58f0a8ffから、origin/main 0a88603を経て最新main 455f7a0edf340bf6c9c66abb79039f1b901b383eへ隔離worktreeをfast-forward同期済み。元mainは既存変更があるため触らない。

## Scope Declaration

- 変更対象: このtask folderのpbi-input.md / plan.md / test-cases.md / status.md / daily-2026-12-03.md / daily-2026-12-04.md、`scripts/work-import.test.mjs`（固定件数テスト名と期待値の2行のみ）、src/content/works/place-name-question-2min.md、src/assets/works/place-name-question-2min.png。
- 追補対象: `scripts/work-import.test.mjs` の固定件数テスト名と期待値の2行だけ。最新main基準38件に対象draft 1件を加えた39件へ更新する。その他のtest/source、#233成果物、別作品は変更しない。
- 変更しない: 元worktree、inbox/workとStudio task-record、history.json、既存レビュー・ワーク、他の完成物、サイト共通UI、X・Instagram投稿。
- 並列実施: なし。制作成果物の統合・保存・検品・公開は単一writer。

## PlanGate追補（2026-12-04: 固定件数テスト）

- `origin/main` が `455f7a0edf340bf6c9c66abb79039f1b901b383e`（PR #233）へ進み、`scripts/work-import.test.mjs` の既存期待値が37から38へ更新されていることを確認。
- そのcommitの既存ワークMarkdownは38件。隔離worktreeには公開対象のdraft `place-name-question-2min.md` が1件追加され、現在39件。記事frontmatterは `published: false`。
- 最新main上で `npm run test:works` は35件中34 pass、1 fail。失敗箇所は `scripts/work-import.test.mjs:188-190` の固定件数のみで、実数39に対して期待値38。
- ユーザーは本チャットの2行変更確認後に「再開してください」と指示。GLM-5.4 PlanGate reviewの合格後に限り、同テストの説明を `all 38 ...` から `all 39 ...` へ、assertの期待値を38から39へ変更する。内容・挙動・他テストは変更しない。
- PlanGate追補・公開予定の対象原稿差分・関連テスト結果を、前回明示承認済みのOpenCode / Z.AI Coding Plan GLM-5.4レビュー分類でhash固定して確認する。画像バイナリ、認証情報、制作証跡、別作業は含めない。review不成立またはblockingがあればテストファイルに触れず停止。

## Implementation Steps

1. 既存継続承認と今回の再開依頼を根拠に、制作成功済み一件だけを対象とする。delivery-proof.jsonのSHA対象7点（画像PNG、report.md、x-post.txt、sources.md、frozen-spec.md、verification.md、site-work.json）を照合する。書誌・既存公開レビュー、taxonomy、slugと画像の衝突も確認する。PlanGateのClaude CLI / GLM-5.3レビューは履歴証跡として保持する。最新mainの規約に従うOpenCode / GLM-5.4 PlanGateレビューを追加ゲートとし、前回明示承認済みの送信分類と今回のhashを照合してレビュー成立・blocking解消を確認するまで実装変更に進まない。
2. works:import dry-runを実行する。成功時のみ通常importし、published:false と画像cmp/SHAを確認する。
3. works:previewをWORKS_PREVIEW=1かつAstro devモードでlocalhost 127.0.0.1:4327に限定して起動し、desktopとviewport変更後のmobileを確認する。最新mainには#233のワーク追加があるため、一覧の対象cardと順序をdesktop/mobileで再確認し、詳細・画像・手順・出典・レビュー導線・noindexも最新baseで確認する。公開コピー4点と「悩み→本の問い→見方の余地→選べる一歩」は人とClaudeで確認する。
4. preview・読者コピー確認を通過したら、GLM-5.4 PlanGate追補reviewの合格後に固定件数テストの名前と期待値だけを38→39へ修正する。その後、対象Markdownのpublishedだけをtrueに変更し、test:works → verify:frontend → check:works-distを順に実施する。変更後のClaude review（既存gate）とOpenCode / GLM-5.4 review（現行gate）の双方を通す。検証またはreviewが失敗した場合は対象のpublishedをfalseに戻し、commit/PR/merge前に停止してstatus/dailyに記録する。
5. 変更差分を確認し、既存Claude review phaseと最新main規約のOpenCode / GLM-5.4レビューがそれぞれ必要な段階で成立し、blocking 0であることを確認してcommit・push・PR・CI確認・squash mergeを行う。GLM-5.3の制作時・PlanGateレビューは履歴として保持し、GLM-5.4を追加する。追加資料が必要な外部reviewは、送信前に対象・宛先・SHAを明示して承認を確認する。PRラベルcodexとcodex-automationが利用可能なら付ける。
6. merge後にPages成功を確認してから、一覧・詳細・相互リンク・共有画像・HTML参照の最適化画像を公開URLで検証する。statusとdailyを更新する。

## Risks And Guards

- 想定リスク: dirty元worktree混入、入力不一致、slug/画像衝突、本人目線と研究範囲の逸脱、検証・レビュー・CI・Pages失敗。
- 回避策: 新規worktreeを使用し、正本を一切編集せず、公開前にSHA・dry-run・下書きpreviewを確認する。実画像を目視し、研究の結果とこの短縮版を区別する。
- scope外に見つけた事項: 親へ報告して停止する。固定件数テストはこのPlanGate追補とGLM-5.4 reviewで明示したテスト名・期待値の2行だけを修正可能とし、ほかの変更は行わない。
- 停止条件: hash/書誌/分類/画像/導線の不一致、衝突、preview・GLM-5.4 review・test・build・CI・Pagesの失敗。レビュー送信への明示承認が未確認、レビュー未成立、またはblocking未解消の場合も次工程へ進まない。published:trueに変更した後の検証失敗時はfalseへ戻し、commit/PR/mergeしない。X/Instagram投稿や別作品は行わない。

## Verification

- 実行するコマンド:
  - npm run works:import -- <absolute site-work.json> --dry-run
  - npm run works:import -- <absolute site-work.json>
  - npm run test:works
  - npm run verify:frontend
  - npm run check:works-dist
- 追加確認: imported asset cmp / SHA / dimensions、previewのlocalhost 127.0.0.1:4327限定起動（WORKS_PREVIEW=1とdev mode）とnoindex、desktop/mobile、公開コピー4点、HTMLと関連リンク、Pages URL・共有画像・最適化画像のバイト。

## Approval

- approver: ユーザー（既存の継続承認、レビュー送信承認、本チャットの2行修正確認後の再開指示）
- publication status: approved
- note: docs/works-publishing.mdの定期制作・新規成功分に対する継続承認が適用され、ユーザーは2026-12-03と12/04に「作業再開してください」と依頼した。前段で制作成功した一件のサイト工程を同じLuna/max実行の続きとして再開し、新たな生成や他既刊の遡及公開はしない。制作後検証を通った後のPR・公開確認まで含む。外部SNS投稿は含めない。
- 2026-12-04 prior review egress: ユーザーの「オケです」により、PlanGate3文書と必要なrepo抜粋をClaude CLI経由でGLM-5.3 APIへ送信することを承認済みで、そのレビューは成立済み。
- current review egress: 最新repo ruleのOpenCode / GLM-5.4を使用する。ユーザーは今回のPlanGate文書、必要な公開規約抜粋、対象ワークの公開原稿差分、関連テスト結果をOpenCode経由でZ.AI Coding Plan GLM-5.4へ送る範囲を承認済み。送信前に `review.py prepare` の対象パス・内容・SHAを照合し、準備された今回hashを承認台帳へ記録する。status/daily、inbox、画像バイナリ、制作証跡、別作業は送信しない。
- 2026-12-04 resumed gate: origin/main 455f7a0と既存draftの現状差、および2行だけの38→39修正をPlanGateに追記。ユーザーは確認後「再開してください」と明示した。前回のGLM-5.4送信承認カテゴリ（PlanGate文書・必要な公開規約抜粋・公開予定対象の差分・関連テスト結果）内で今回のhashを再確認し、review合格後にのみtestを編集する。
