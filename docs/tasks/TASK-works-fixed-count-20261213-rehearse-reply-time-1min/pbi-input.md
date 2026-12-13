# ワーク追加に伴う固定件数テストの更新要件

「返事のひと言を用意する1分」（rehearse-reply-time-1min）を非公開で取り込んだ後、npm run test:works は35件中34件成功した。唯一の失敗は scripts/work-import.test.mjs:188 の all 41 current work Markdown files pass the narrow reader-copy guard で、190行目の固定件数は期待41、実測42。取り込み前の同テストは35件全件成功し、元の Markdown が41件であることを確認済み。

新規下書きの1件を加えた42件を検査する。件数の期待値とテスト名を42に更新し、既存の全 Markdown に対する読者向けコピー検査を維持する。
