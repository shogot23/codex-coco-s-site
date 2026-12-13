# 掲載計画

- 分類は publish/dev-critical。2026-12-13 時点の origin/main（743bf34）から切った専用 worktree を使う。
- 変更範囲は `src/content/works/rehearse-reply-time-1min.md`、`src/assets/works/rehearse-reply-time-1min.png`、本タスクの計画・検証・作業記録。
- Visual thesis。既存の Works の詳細構成を使用し、窓辺のココちゃんと時計の絵を、返事の時刻を選ぶ手順への入口にする。
- Content plan。追加の頼みごとをその場で引き受けそうになる困りごとから始める。先に返事の時刻を考える余地と、一文を試すか、休む・相談する・終えるかの選択を渡す。原稿、画像、研究の限界を納品内容と照合する。
- Interaction thesis。Works 一覧から詳細を開き、画像と手順を手がかりに練習する。詳細と関連書評の双方から移動できることを、PC とモバイルで確認する。

1. 納品7点、PNG 1080×1350、既存 slug と画像の非衝突、関連レビューの公開状態・書名を確認する。
2. repo の PlanGate とレビューを経て、`npm run works:import -- <site-work.json> --dry-run`、通常 import の順に行う。対象は `published: false` で取り込む。
3. `npm run test:works` を実行する。固定件数検査だけが失敗した場合は、実測、失敗テスト名、最小差分を追補計画に記録して停止する。
4. `npm run works:preview` で localhost の一覧、詳細、画像、手順、出典、関連レビューとの往復を確認する。対象の `published` だけを true にする。
5. `npm run test:works`、`npm run verify:frontend`、`npm run check:works-dist` を実行する。公開 HTML の導線、OG と共有画像を dist で確認する。
6. Claude review gate と repo が定める GLM-5.4 ゲートについて、送信範囲の承認、構造化された結果、blocking 0 を確認する。PR の差分、head CI、mergeable を確認し、squash merge する。
7. merge SHA と Pages の成功を照合する。公開一覧、詳細、書評との往復、出典、共有画像、HTML が参照する最適化 WebP と dist のバイト一致を確認する。結果を status と当日の作業ログに記録する。
