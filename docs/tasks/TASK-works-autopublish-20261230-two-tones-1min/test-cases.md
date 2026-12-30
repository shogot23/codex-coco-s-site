# Test Cases

## Input and import

- [ ] 7点が存在し、記録済みSHAと一致する。PNGは1080×1350。
- [ ] JSONのslug、書名、公開書評ID/title、taxonomy ID、sources、手順が現行schemaと一致する。
- [ ] slugと画像の出力先に既存ファイルがない。
- [ ] dry-runが成功し、通常import後も対象workは `published:false`。
- [ ] import後のPNGが入力PNGとbyte一致し、記事にHTMLや画像埋め込みがない。
- [ ] 限定フレーズ検査と目視に通り、本人目線、本と本人の経験の根拠、翻案/研究限界が保たれる。AIの調査事情・第三者レビュー視点・読了や体験の推測がない。

## Preview

- [ ] `npm run test:works-preview` がdesktop/mobileで一覧、詳細、画像、3手順、書評導線と横はみ出しを確認して成功する。
- [ ] desktop: 一覧にタイトル・悩み・1分が表示される。
- [ ] desktop: 詳細で画像、3手順、出典、本の書評への往復リンクが確認できる。
- [ ] mobile 360px: 一覧にタイトル・悩み・1分、詳細に画像・3手順・出典・書評へのリンクが読め、横はみ出し・導線の崩れがない。
- [ ] 説明だけに頼らず、画像と記事の両方で悩み→見方の余地→選べる一歩が対応する。
- [ ] 本から受け取った問いと日常向け翻案、研究メール実験と今回の短縮版（対象/手順）の違いを読める。休む・相談する・ここで終える選択、対象範囲、中止目安、短縮版未検証も読める。

## Published output

- [ ] 対象Markdownだけ `published:true`。
- [ ] `npm run test:works` 成功（固定件数52）。
- [ ] `npm run verify:frontend` 成功。
- [ ] `npm run check:works-dist` 成功。対象URL、OG/shared imageと最適化画像が出力される。
- [ ] Claude/GLMの最終差分・merge前レビューが成立し、blocking 0。
- [ ] PRのchanged filesとCIが想定どおり。Pages deploy成功。
- [ ] 公開一覧、詳細、書評相互リンク、HTMLが参照する共有画像/配信画像を実物確認する。
