# Plan

## Task

- task-id: TASK-works-autopublish-20261224-name-the-story-1min
- related pbi: `pbi-input.md`

## Intent

- 何を変えるか: 承認済みワークと同梱PNGを新規Works記事として登録し、対象記事だけを公開状態にする。
- なぜ今やるか: ユーザーの今回の明示指示と、定期制作の継続承認に基づきサイト工程を再開するため。

## Scope Declaration

- 変更対象ファイル:
  - `src/content/works/name-the-story-1min.md`
  - `src/assets/works/name-the-story-1min.png`
  - `scripts/work-import.test.mjs`（固定件数のテスト名・期待値のみ46→47）
  - `docs/tasks/TASK-works-autopublish-20261224-name-the-story-1min/{pbi-input.md,plan.md,test-cases.md,status.md,verification.md}`
  - `inbox/daily/2026-12-24.md`
- 変更しないもの: 他のwork、review/gallery、UI・依存・CI、納品inbox原本、制作job、SNS、画像。importした記事の初回生成後、公開切替では対象記事の `published` だけを変更する。

## Parallel Work Check

- [ ] P1: 同時に進めるべき独立タスクが2つ以上ある
- [ ] P2: 各タスクの対象（ファイル・調査範囲）が完全に分離されている
- [ ] P3: 順序に依存がない（どちらが先でも成立する）

単一writerで実施する。

## Implementation Steps

0. `origin/main` をfetchしてbase `6cbe0872af0444cd87087da366d98142e6ea34cc` を確認し、そのcommitから専用worktree/branchを作成する。作業開始前にorigin/mainがこのSHAより先へ進んでいた場合は停止し、現行PR/main状態を確認してからPlanGateを更新・再レビューする。元mainのdirty差分、別worktreeの12/18 practice-question、既存PR #223に触れない。作成済みworktreeでもbaseとclean状態を再確認する。
1. GLM応答検証エラーを診断する。過去のCLI出力は `stage=response` / `missing or unknown review field` / `hash_equal=false` / `schema_or_target_mismatch` まで確認でき、失敗した生payloadは保存されていない。したがって特定の欠落キーは断定しない。今回の復旧は、正確なroot keyと対象SHAを明示し、JSON一個・markdown wrapperなし・ツール禁止の指示、2-step専用agent、600秒上限を使う既存runnerで行う。実際の `zai-coding-plan/glm-5.4` と `review_received` の検証結果を記録する。再発時は同じ対象を一度だけ再試行し、未成立なら停止する。
2. 納品7点のdelivery.json照合、PNG形式・1080×1350寸法、書評・書誌・研究出典、slug/image衝突、公開状態、固定件数を確認する。
3. inbox原本を変えず、照合用のsite-work.jsonとPNGだけを `/private/tmp/coco-site-input-name-the-story-1min` にコピーして、改訂packageとのbyte一致を確かめる。dry-run成功後、改訂packageのsite-work.jsonを絶対パスで指定して通常importし、生成画像のbyte一致と `published:false` を確認する。
4. PC/モバイルのlocalhostプレビューで一覧・詳細・画像・手順・書評への往復・出典・noindexを確認する。読者向けcopyを5点（悩み、問い、見方の変化、任意の一歩、研究限界）と、運用の4点（本人の目線、AI監査/第三者視点の排除、本と本人の経験の根拠、引用/翻案と研究限界）で読み直す。
5. まず `scripts/work-import.test.mjs` の既存固定件数テスト名と期待値だけ46→47へ変更し、`git diff -- scripts/work-import.test.mjs` がこの2箇所だけで、他のassertion/guardに変更がないことを確認する。次に対象Markdownの `published` だけtrueにする。
6. test:works、verify:frontend、check:works-distと生成物検査を行う。失敗は記録して解消し、同じ確認を再実行する。
7. source差分を完成させ、送信前にreview packetの秘密情報・個人情報を確認する。最終レビューpacketは `pbi-input.md`、`plan.md`、`test-cases.md`、対象Works Markdown、固定件数test fileを含む。結果を後から記録する `verification.md` / `status.md` とrecord-fastのdailyはpacketから除外し、機密・個人情報がないことを別途確認する。このpacket範囲とSHAをverification.mdへ事前記録し、Claude CLIのarch→diffとOpenCode/Z.aiのGLM-5.4レビューを行う。両レビュー結果はverification.mdへ追記し、packet対象ファイルを以後変更しない。同じpacket SHAとsource差分をcommit・PR・merge各ゲート直前に再確認し、変更があれば次工程へ進む前に両レビューを再実行する。CI成功とmerge可能状態を確認してsquash mergeする。
8. Pages成功後に一覧・詳細・書評相互リンク・共有画像・最適化画像を本番URLで確認する。`status.md`とdailyのpost-deploy記録を更新し、main直commitはせずcloseout用PRでレビュー・CI・squash mergeする。

## Risks And Guards

- 想定リスク: 出典不一致、slug/image衝突、画像バイト差異、本文の本人経験や研究効果の過剰主張、対象外差分、件数テスト不一致。
- 回避策: 7点のSHA-256とcmp、公開済み書評のtitleとpublished、study originalのmethod/result/limitation、dry-run、プレビュー、テスト、必須レビューを段階ごとに確認する。
- scope外に見つけた事項の扱い: 停止条件に当たる場合は次工程へ進まず、証拠と再開点をstatusへ記録する。
- 研究上の表現: Healy et al. (2008)の実験と、この1分の「物語に題をつける」翻案を区別し、短縮版が未検証である説明を維持する。

## Verification

- 実行するコマンド:
  - `npm run works:import -- [改訂packageのsite-work.json絶対パス] --dry-run`
  - `npm run works:import -- [改訂packageのsite-work.json絶対パス]`
  - `git diff -- scripts/work-import.test.mjs`
  - `npm run works:preview`
  - `npm run test:works`
  - `npm run verify:frontend`
  - `npm run check:works-dist`
  - `git diff --check`
- 追加確認: PC 1440×900とmobile 390×844、対象と書評の双方向link、画像とWebP variants/OG参照、draft除外、公開HTML内の主要copy、成果物の追加範囲、review target hash、CI、Pages、配信HTMLと画像SHA。

## Approval

- approver: Codex execution owner under the user's explicit release request and the repo's continuing authorization for new scheduled-work deliveries
- status: approved
- note: ユーザーの明示指示は「GLMの応答検証エラーの原因を調べて解消し、作業を再開してサイト公開・本番確認まで最後まで実施してください。」。`docs/process/lightweight-plangate.md` は個人運用のowner自己承認を許容する。ownerのPlanGate承認は、実装後の独立したClaude/OpenCodeレビュー（blocking 0を必須）とともに記録する。本計画は変更範囲・手順・検証・停止条件を実装前に固定した。
