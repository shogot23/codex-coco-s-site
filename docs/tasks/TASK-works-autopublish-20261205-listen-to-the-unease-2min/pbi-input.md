# PBI Input

## Task

- task-id: TASK-works-autopublish-20261205-listen-to-the-unease-2min
- title: 『夏帆─The Tale of KAHO─』「引っかかりを聞く2分」のサイト掲載
- owner: Codex single writer (gpt-6-luna/max)
- date: 2026-12-05

## Request Summary

- 依頼: 今回新規完成した成果物1件のサイト工程を再開し、条件を満たせば公開後確認まで進める。
- 承認根拠: 最新 `origin/main` の `docs/works-publishing.md` 冒頭と保存済み自動化タスクにある新規成功分の継続承認、今回の「最後まで実施してください」という再開指示。
- 制作: 7点納品、SHA照合、画像確認、コピー・研究範囲レビューは完了済み。詳細と原典照合はStudio task-recordを参照。

## Goal

- 対象: `listen-to-the-unease-2min`、関連review `kaho-the-tale-of-kaho`。
- 完了条件: 最新 `origin/main` 起点の隔離worktreeでdry-run、通常import、下書きpreview、必須検証、必要レビュー、PR/CI/merge、Pagesと公開URLの実確認を通過する。失敗時はそのゲートで停止し再開点を記録する。

## Scope

- 含める: 本PlanGateの4文書、日次記録、対象work Markdown/PNG、失敗時に必要性が確認された場合の固定件数テストの最小修正。
- 含めない: 他作品・過去作品、inbox/history/Studio記録の変更、X/Instagram実投稿、元worktreeの変更、無関係なUIやテスト修正。
- 対象原本: `/Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-12-05_0812_listen-to-the-unease-2min/site-work.json` と同フォルダの6成果物。

## Constraints

- 分類: `publish/dev-critical`。
- 最新 `origin/main`: `0330c8ef70e5b5755fab757f69d849b8fd177acb`。
- 元mainはdirty。変更せず、専用branch/worktreeだけを使う。
- 本人目線、公式書誌と本人の公開レビュー、翻案と研究の限界、短縮版未検証の区別を維持する。
- 公開成功時も対象の `published` のみtrueにする。X/Instagramの投稿と過去分の遡及掲載は禁止。
- 外部レビュー送信承認は制作7資料の既存レビュー範囲に限る。PlanGate・実装差分など追加資料を外部送信する必要が生じた場合は、対象・宛先・SHA-256を親へ提示し、明示承認までレビュー送信とcommit/PR/mergeを止める。

## References

- `AGENTS.md`, `docs/parallel-dev-config.md`, `docs/works-publishing.md`
- `docs/brand/reading-with-coco-brand-strategy.md`, `docs/brand/reading-with-coco-content-guidelines.md`, `docs/brand/reading-with-coco-ai-operations.md`
- source `site-work.json` SHA-256: `7413b140867d8c508db5185c51264f8bed9ee7f2bb0f007516e86ce99f9f9a1d`
- production proof: `/Users/shogo/Projects/coco-book-infographic-studio/jobs/20261204-夏帆─The-Tale-of-KAHO─/task-record/delivery-proof.json`
