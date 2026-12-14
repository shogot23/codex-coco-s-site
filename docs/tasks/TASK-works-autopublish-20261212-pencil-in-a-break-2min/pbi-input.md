# PBI Input

## Task

- task-id: TASK-works-autopublish-20261212-pencil-in-a-break-2min
- title: 「休む時間を仮置きする2分」をサイト掲載
- owner: /root/site_release（単一writer）
- date: 2026-12-12

## Request Summary

- 依頼の要約: 『死ぬ瞬間の5つの後悔』の新規ワーク1件を、検証済み納品からサイトへ掲載し、本番URLまで確認する。
- 背景: ユーザーは制作後のサイト掲載と公開確認まで続けるよう明示した。定期Cocoの現行公開規約は、新規に完成した成果物の自動公開を継続承認として定めている。

## Goal

- 達成したいこと: `pencil-in-a-break-2min` を既存の公開レビューへ結び、サイトで公開する。
- 完了条件: 下書きプレビュー・ブランド確認・必要なレビュー・検証・PR・CI・Pagesを通し、一覧、詳細、書評との相互リンク、共有画像、最適化画像を本番URLで確認する。
- 公開対象: 2026-12-12納品「休む時間を仮置きする2分」1件のみ。

## Scope

- 含める:
  - `src/content/works/pencil-in-a-break-2min.md` と `src/assets/works/pencil-in-a-break-2min.png` の追加。
  - 本タスクのPlanGate、status、日次記録。
  - 実際に固定件数テストが新規Markdown 1件だけを理由に失敗した場合、既存のテスト名と期待値を41件から42件へ2行だけ変更する案。実際に固定件数だけで失敗したと確認できた場合に限る（ユーザーの条件付き承認済み）。
- 含めない:
  - 他の納品物の公開・遡及公開、SNS投稿、既存の公開内容やUIの変更、無関係なテスト修正。
  - 元のdirty checkout、既存worktree、未追跡ファイルの変更。
  - 外部レビューへ送る資料の範囲拡張。対象・ハッシュ・宛先の許可が確認できるまで送信しない。

## Constraints

- 既存運用との整合: `docs/works-publishing.md`、最新の `AGENTS.md` と `docs/parallel-dev-config.md` を使う。定期制作のサイト工程は `gpt-6-luna / max`・最新 `origin/main` の隔離worktree・単一writer。
- 納期 / 優先度: ユーザーの「最後まで」の依頼に従い、各ゲートを通過したら公開確認まで続ける。
- 触ってよいファイルや領域: 本task directory、対象slugのMarkdown/PNG、固定件数テスト（上記条件のみ）、PR/CI/Pagesに必要な範囲。
- 作業基点: `origin/main` 743bf34e0d91d1d33aa318781c2337cd40aae87e。
- 元のcheckout: dirtyのため読み取りのみ。隔離worktreeを使用する。

## References

- 関連ドキュメント: `AGENTS.md`, `docs/parallel-dev-config.md`, `docs/works-publishing.md`, ブランド戦略・content guidelines・AI operations。
- 関連 issue / PR: 無関係なPR #223はopen。変更しない。
- 納品原本: `/Users/shogo/Projects/codex-coco-s-site-main/inbox/work/2026-12-12_2144_pencil-in-a-break-2min/site-work.json`

## Notes

- 領域固有メモ: 納品と制作レビューは別工程で完了済み。サイト側では画像・手順・出典・書評リンク・著者本人の目線を原本と照合する。
- 未確定事項: 実import後の固定件数テスト結果。公開用レビュー対象・送信先の最終範囲は PlanGate を固定してから親へ提示し、許可を待つ。
