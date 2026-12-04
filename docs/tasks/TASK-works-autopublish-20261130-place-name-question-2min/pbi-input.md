# PBI Input

## Task

- task-id: TASK-works-autopublish-20261130-place-name-question-2min
- title: 『ハヤブサ消防団 森へつづく道』「町の由来をたずねる2分」のサイト掲載
- owner: Codex single writer
- date: 2026-12-04

## Request Summary

- 依頼の要約: 11/30定期制作で完成し、制作検証済みの新規成果物1件について、承認済みのサイト掲載工程を再開し、公開と公開後確認まで進める。
- 背景: 前回のLuna/max制作は完了したが、サイト用worktreeと報告を残さず停止していた。今回は新規生成や既刊成果物の遡及公開を行わない。

## Goal

- 達成したいこと: place-name-question-2min を review hayabusa-shobodan-mori-e-tsuzuku-michi-ikeido-jun に結び、プレビュー・レビュー・CI・Pagesを通して公開する。
- 完了条件: 公開記事、関連レビューへの双方向導線、共有画像と配信画像を公開URLで確認し、CIとPagesが成功する。失敗時はそのゲートで停止し、再開地点を記録する。

## Scope

- 含める: 本タスクのpbi-input.md / plan.md / test-cases.md / status.md / daily-2026-12-03.md / daily-2026-12-04.md、scripts/work-import.test.mjs（固定件数テストの2行のみ）、src/content/works/place-name-question-2min.md、src/assets/works/place-name-question-2min.png。review-requirement.mdを必須要件、review-context.mdを必要なrepo規約抜粋として、今回のGLM-5.4 PlanGateレビュー対象に含める。status/daily、inbox、画像バイナリ、制作証跡は送信対象に含めない。
- 含めない: 新規生成・原稿改稿、他ワークの公開、inbox / history / 制作証跡の変更、X・Instagramへの実投稿、元worktreeの変更。

## Constraints

- 既存運用との整合: publish/dev-critical。最新origin/mainから作った専用worktreeとcodex/ branchだけで単一writer運用。公開はdocs/works-publishing.mdに従い、レビューは最新AGENTS.md / docs/parallel-dev-config.mdが指定するOpenCode / GLM-5.4を追加ゲートとして使う。過去のClaude CLI / GLM-5.3レビューは履歴証跡として保持し、代替にはしない。
- 触ってよいファイルや領域: 上記scopeのファイルとPlanGate記録のみ。制作物inboxとStudio task-recordは読み取り専用。元worktree内の既存変更・未追跡ファイルは保持。
- 公開承認: docs/works-publishing.mdにある「定期制作で新規に完成した成果物の全検証通過後に同一実行内で進める」継続承認と、12/03・12/04の「作業再開してください」に基づく。
- GLM-5.4レビュー送信: ユーザーは今回のPlanGate文書、必要な公開規約抜粋、対象ワークの公開copy/diff、関連テスト結果をOpenCode 2.4.2経由でZ.AI Coding Planのzai-coding-plan/glm-5.4へ送る範囲を承認済み。各送信前にreview.py prepareの対象ファイル・本文・SHAを確認し、この承認カテゴリ内であることを記録する。画像バイナリ、認証情報、制作証跡、別作業は送信しない。
- 画像: /Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-11-30_2215_place-name-question-2min/ハヤブサ消防団 森へつづく道_町の由来をたずねる2分.png。SHA-256 b7b68a1f994335bc33ca1e05ab6eda969af1fde0653911f584f209c2f36cac83。
- 書誌: 書名 ハヤブサ消防団 森へつづく道、著者 池井戸潤。公開reviewのtitleを照合する。

## References

- repo rules: AGENTS.md、docs/parallel-dev-config.md、docs/works-publishing.md
- brand sources: docs/brand/reading-with-coco-brand-strategy.md、docs/brand/reading-with-coco-content-guidelines.md、docs/brand/reading-with-coco-ai-operations.md
- input: /Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-11-30_2215_place-name-question-2min/site-work.json
- delivery audit: /Users/shogo/Projects/coco-book-infographic-studio/jobs/20261130-Coco修復ワーク-20261130/task-record/delivery-proof.json
- latest base: origin/main = 455f7a0edf340bf6c9c66abb79039f1b901b383e (2026-12-04; PR #233)

## Notes

- 悩み「見慣れた道を通り過ぎるばかり」から、本の問い「町の過去が景色をどう見せるか」へ進み、由来の問いを一つ残す。答えを一文読む・後で人に聞く・休む・終える選択肢を保つ。
- 本人の公開レビューを読後感の根拠にする。第三者視点やAI調査事情を公開文に含めず、日常向けの翻案と研究の条件を区別し、短縮版自体は未検証と記す。
