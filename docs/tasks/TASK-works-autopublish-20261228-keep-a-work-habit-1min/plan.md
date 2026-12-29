# Plan

## Task

- task-id: TASK-works-autopublish-20261228-keep-a-work-habit-1min
- related pbi: pbi-input.md

## Intent

- 何を変えるか: 新作1件と、その追加後も全作品の reader-copy guard を検査するための固定件数名・期待値を追加する。
- なぜ今やるか: 今回完成した新作は本人の継続承認内にあり、原本と公開用JSONの照合も済んでいる。
- visual thesis: 1080×1350 の納品画像を記事の主画像として使い、列に焦る場面からメモへ向かう金色の光が続けたい工夫へ視線を案内する。
- content plan: 同僚の昇進に焦る気持ちから『列』の「その列に並びたい？」という問いへ進み、同じ仕事の前回と今回を比べる。研究対象と日常への翻案を分け、休む・相談する・終える余地を残す。
- interaction thesis: 一覧から詳細へ進み、画像・3手順・出典・『列』の書評への相互リンクを確認できる。読者は工夫を一つ選ぶ、休む、相談する、その場で終えることができる。

## Scope Declaration

- 変更対象:
  - `src/content/works/keep-a-work-habit-1min.md`
  - `src/assets/works/keep-a-work-habit-1min.png`
  - `scripts/work-import.test.mjs` の固定件数テスト名と期待値 50→51 の2箇所のみ
  - `docs/tasks/TASK-works-autopublish-20261228-keep-a-work-habit-1min/{pbi-input.md,plan.md,test-cases.md,input-check.md,status.md,daily-2026-12-29.md}` と、必要最小限の同ディレクトリ内レビュー・公開検証記録
- 変更しないもの: 元のdirty worktree、制作job、inbox成果物、既存のwork/review/gallery、画像、UI、関係ないテスト、SNS、設定。
- base: `origin/main` `9d7a729f24618f313fbaef258f995eddf9f0dd3d`。`phone-at-dinner-1min` を含む50件を確認。対象slug/画像との衝突なし。公開書評 `retsu` の `title` と `bookTitle` は `列`。前回の5001b07起点のworktreeと記録は保全するが、今回の検査・レビュー証跡として再利用しない。

## Parallel Work Check

適用外。単一writerが依存順のあるサイト工程を逐次実施する。独立した並列サブタスクはない。

## Implementation Steps

1. この PlanGate を Claude CLI glm-5.3 と OpenCode GLM-5.4 で arch review し、両方でレビュー成立・blocking 0を確認する。
2. 同じ納品JSONで dry-run を行い、成功後に通常importする。新作は `published:false`、PNGは1080×1350かつ入力とbyte一致を新worktreeで確認する。
3. localhost preview で desktop/mobile viewport を確認し、一覧・詳細、画像、手順、研究限界と任意の終わり方、本との相互リンクを見る。
4. preview合格後に対象作の `published` だけ true にする。作品数固定テストの名と期待値を新作込みの51件へ更新する。
5. 対象作が `published:true` の状態で `npm run test:works` → `npm run verify:frontend` → `npm run check:works-dist` を順に実行する。全コマンドが成功し、check:works-distで公開HTMLと最適化画像が検出されてから、ClaudeとGLMの差分レビューを行う。
6. 最終差分を両CLIでレビューし、blocking 0を確認後に commit / push / PR。CI成功と差分・merge可能状態を確認し、merge前に両CLIで再審査してsquash mergeする。
7. Pages deploy後、本番一覧・詳細・書評相互リンク・共有画像・HTMLが参照する最適化画像を確認し、status と daily を更新する。

## Risks And Guards

- 想定リスク: 既存slug/画像との衝突、公開前の下書き漏れ、研究効果の過剰な一般化、作品数固定テストの不一致。
- 回避策: 衝突と書評名を先に確認し、入力SHAとimportのbyte一致を確認する。previewと公開後のローカル検査を両方通す。研究限界と未検証を保ち、固定件数はこの一件分だけ変更する。外部レビュー送信前にPlanGateと対象差分から秘密・個人情報・制作jobの非公開情報を除き、このtaskに必要な資料だけに絞る。
- scope 外に見つけた事項は直さず、statusに記録する。各 gate が失敗したら次へ進まない。

## Verification

- 実行コマンド:
  - `npm run works:import -- <absolute-path-to-site-work.json> --dry-run`
  - `npm run works:import -- <absolute-path-to-site-work.json>`
  - `npm run works:preview`
  - `npm run test:works`
  - `npm run verify:frontend`
  - `npm run check:works-dist`
- 追加確認: 7点SHA、入力/取込PNGのbyte一致、preview desktop/mobile、本文4点チェック、本番画像のSHAと実表示。

## Approval

- approver: ユーザーの今回のサイト公開・本番確認の明示依頼と `docs/works-publishing.md` の継続承認。単一writerと推論レベルは親の実行記録で確認済み。
- status: approved
- note: 再開時にorigin/mainが9d7a729へ進んだため、新baseでPlanGateを再審査。packet `202a17d9d86af462a31394a64d2eec24123af5c385f0fa38216bf8f3bc537443` でClaude glm-5.3 arch と OpenCode GLM-5.4 が成立しblocking 0。6件のLow advisoryはreview-evidence.mdに記録し、該当する検証を実装・配信時に実施する。

## Revision Log

- rev.1: 初回PlanGateを作成。OpenCode GLM-5.4は `c1e0e4046386d2f028d2e318d4fe9863813aba4ea41592b8fdd77adf14ba1fad` で `review_received/pass`、blocking 0。仮想例・研究範囲・書評の参照行の明記、ローカル検査後の差分レビュー、審査資料の個人情報除外を推奨するLow advisory 3件に対応。
- rev.2: 上記3点をtest-cases/planへ反映し、入力JSON・書評・件数テスト・運用文書を限定した再審査packetに加える。
- rev.3: GLM-5.4 retry とClaude glm-5.3 arch が `0bab0cce2876738d68778dad2b220fb0fc90b3bdf17d3aebc37a7d84c94fda69` でpass、blocking 0。両レビューのLow advisoryはstatusに理由を記録し、scope外の原本・画像・公開コピーは変更しない。
- rev.4: 利用上限後に再開。最新main `9d7a729` は `phone-at-dinner-1min` 公開を含み、作品数が50件へ増加。作業証跡を保全したうえで新branch/worktreeへ切替え、件数を50→51に更新。前回の検査・レビュー結果は再利用せず、このPlanGateを再審査する。
- rev.5: 2026-12-29の再審査でClaude glm-5.3 archとOpenCode GLM-5.4が同じpacket hashでpass、blocking 0。各Low advisoryの処置と後続検査をreview-evidence.mdに記録。
