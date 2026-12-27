# Plan

## Task

- task-id: TASK-works-autopublish-20261227-reader-next-step-2min
- related pbi: pbi-input.md

## Intent

- 何を変えるか: 納品済みの新規ワーク1件を追加し、プレビュー後に公開する。
- なぜ今やるか: 今回分の制作成功を確認し、本人のサイト公開指示と継続承認の範囲内にある。
- visual thesis: 1080×1350の納品画像をそのまま使い、悩み、読み手の目、書き換えるか休むかの選択が順に伝わるようにする。
- content plan: 書評の「誰に何を届けたいか」を本人の目線で日常の案内文へつなぐ。児童生徒の説得文研究と翻案を分け、短縮版の未検証と中止余地を明記する。
- interaction thesis: 一覧から詳細へ進み、画像・3手順・出典・書評を確認できる。読む人は一語を直す、休む、相談する、そこで終える選択ができる。

## Scope Declaration

- 変更対象: src/content/works/reader-next-step-2min.md; src/assets/works/reader-next-step-2min.png; scripts/work-import.test.mjsの固定件数名と期待値48→49; 今回E2Eで確認したpurchaseLinks書誌形式を検査するtests/e2e/works.spec.tsの読み取り互換部分のみ; このtaskのPBI、plan、test-cases、status、daily記録。
- 変更しないもの: 元のdirty worktree、ほかのinbox/作品、共有設定、SNS、画像、既存ブランド・UI・運用文書。
- base: origin/main 37ed149331a4245c177108597ded261995669aa5。対象slug/画像の衝突なし。関連書評は公開済みで書名一致。

## Revision Log

- rev.1: 初回PlanGate。Claude/OpenCodeの計画レビュー合格後に作品を取り込んだ。
- rev.2: `verify:frontend` の E2E で、今回の関連書評が持つ1行JSON形式の `purchaseLinks` を既存テストが読めず、原稿内URLを0件と判定することを確認した。既存書評50件の形式を調べると、48件は複数行YAML、2件は1行JSON配列だった。今回のサイト公開を完了するため必要な確認修正として、tests/e2e/works.spec.tsにJSONとYAMLの両方を読む処理を加える。原稿記載URLと実ページURLの完全一致・重複なしの検査を維持し、書評本文・購入先・本番機能は変更しない。rev.2の実装前に両CLIで再審査する。

## Parallel Work Check

- [ ] P1: 独立タスクが2つ以上ある
- [ ] P2: 対象が完全に分かれている
- [ ] P3: 順序依存がない

依存順のある単独作業として進める。

## Implementation Steps

1. PlanGateをClaude CLIとOpenCode GLM-5.4で審査し、blocking 0を確認してから変更する。
2. 指定JSONでdry-run後に通常importし、published:falseとPNGのSHA/byte一致を確認する。
3. 下書きをPC・mobile viewportでpreviewし、画像、手順、書評・出典導線、本人の声、研究限界と任意の終わり方を確認する。
4. preview合格後に対象のpublishedだけtrueへ変更し、期待件数とテスト名を48→49にする。
5. npm run test:works → npm run verify:frontend → npm run check:works-dist を実行する。初回verifyで購入先URLを0件とするE2E失敗が発生したため、既存テストがJSON配列のpurchaseLinksを読み取れない点だけを直して両CLIで再審査する。JSON配列と複数行YAMLを扱い、原稿記載のもしもURLと実ページのURL完全一致・重複なしの検証を維持する。既存書評やリンク、本番挙動を変えず、テストを除外・緩和しない。再審査通過後、検証コマンドをこの順で再実行する。
6. 最終差分を両CLIで審査し、合格後commit/PR。CIとmerge可能状態を確認し、merge前に両レビューと差分を再確認してsquash mergeする。
7. Pages成功後、一覧・詳細・書評相互リンク・共有画像・最適化画像を本番で確認し、当taskディレクトリのstatus.mdとdaily-2026-12-27.mdを更新する。

## Risks And Guards

- 想定リスク: base上のslug衝突、公開前の誤表示、固定件数テスト、読書体験や研究効果の過剰な推測。
- 回避策: 最新mainから隔離し、7点SHA・書評名・PNG寸法・衝突を確認。previewとレビュー後のみ公開し、今回追加に必要な件数1点だけ更新する。URL抽出修正ではJSON配列とYAML配列を読み取る一方、各期待URLの実URLとの完全一致と重複検査を維持する。
- scope外に見つけた事項は変更せず記録する。

## Verification

- 実行コマンド: npm run works:import -- <絶対site-work.json> --dry-run; 通常import; npm run works:preview; npm run test:works; npm run verify:frontend; npm run check:works-dist。verify:frontendのworks round-tripで1行JSON purchaseLinksを読むケースと複数行YAMLケースを含めて再確認する。
- 追加確認: 画像・本文・研究範囲・PC/mobile preview・公開HTML・本番画像の実バイト。

## Approval

- approver: 本人の今回分公開指示と継続承認。指定実モデルgpt-6-luna/maxは親セッション記録で確認済み。
- status: rev.1 approved; rev.2 review pending — 本人の「最後まで（サイト公開）」指示には、対象1件の公開に必要な既存E2E読取互換修正を含める。rev.2のClaude/OpenCode計画レビューが通るまで、E2Eファイルは変更しない。
- note: 12/25回に完成した対象1件だけ。審査対象から秘密情報・個人情報を除く。両CLIのhash/構造化応答をstatusに記録する。

