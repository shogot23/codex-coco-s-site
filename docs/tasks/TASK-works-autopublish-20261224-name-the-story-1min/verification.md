# Verification

## 対象と納品確認

- 対象: 「物語に題をつける1分」/ `name-the-story-1min` / 『幸福になりたいなら幸福になろうとしてはいけない』。
- 改訂package: `inbox/work/2026-12-24_1548_name-the-story-1min`。reader jobのdelivery receiptに記載された7点すべてのSHA-256が一致し、`cmp:true`、履歴52件目を確認した。
- `site-work.json`: `slug=name-the-story-1min`、`relatedReview=koufuku-ni-naritai-nara-koufuku-ni-narou-to-shite-wa-ikenai`、`published:false`。PNGは1080×1350、SHA-256 `c8541ed8714c704a7bd5f6ecb6c3974bf2c54091d1115b42ffa1653ef2b2852f`。
- 7点SHA-256:
  - PNG: `c8541ed8714c704a7bd5f6ecb6c3974bf2c54091d1115b42ffa1653ef2b2852f`
  - `report.md`: `767063d4f789c043313bbd20eca9425298730161fb8f418051d429e088ebc5e0`
  - `x-post.txt`: `d146d57a99ebb22bad2a65d650408506389773539d05b16c1f2449c3a785571c`
  - `sources.md`: `f2347d138c48092fc65bd36f5b8dcbb5eacc2168c450160482ee0c05a8086abd`
  - `frozen-spec.md`: `9f66250cd5d277f9bf461e005d87473579bbe7d223f811e76f7643b224a20445`
  - `verification.md`: `908aef55c18a8b71b66b6af7fe4d35968375baee3176bec3935d40997fe86675`
  - `site-work.json`: `0234507f800afd1af7204cf6f250cb116fec3fab9595decfe8c4bb88993d7856`
- 旧importのMarkdown/PNGは生成済み2ファイルと照合して一時退避し、公開対象の同じslugを削除した。旧Markdown SHA-256 `ed442157f104dea858848543559f32d6aa21a62418f703211f0f649074cd2eb0`、旧PNG SHA-256 `3b11321f839e54074b1ed85b6d623a568fa369bcf6837ce7a67705daef7ff1cd`。改訂版のsite-work.jsonとPNGは照合用stagingへbyte一致で複製した。

## Import・表示・公開状態

- 改訂packageのsite-work.jsonを絶対パスで指定したdry-runは成功。出力先は`src/content/works/name-the-story-1min.md`と`src/assets/works/name-the-story-1min.png`、`published:false`。
- 通常importも成功。生成PNGは改訂package原本と`cmp`一致し、SHA-256は`c8541ed8714c704a7bd5f6ecb6c3974bf2c54091d1115b42ffa1653ef2b2852f`。
- PC 1440×900とmobile 390×844で一覧・詳細・画像・本文・レビュー/ギャラリー導線を確認した。mobileのdocument widthは390pxで横overflowなし。プレビューは`noindex, nofollow`。
- 研究説明はHealy et al. (2008)の実験と今回の題付けワークを区別し、短縮版未検証の注記を表示。小さなミスへの悩み、見方の変化、休む/相談する/ここで終える選択が一覧・詳細にある。
- 公開切替前の記事を保存して比較した。差分は`published:false`から`published:true`の1行だけ。固定件数testは既存テスト名と期待値だけ46→47に変更した。

## ローカル検証

- `npm run test:works`: 35 passed、0 failed。
- `npm run verify:frontend`: 最初のsandbox実行ではPlaywright webServerが127.0.0.1:4321にbindする際にEPERM。listen許可付き再実行ではlint、typecheck、build、E2Eが成功。Astro checkは0 errors / 0 warnings / 0 hints。Playwrightは163 passed / 7 skipped。
- `npm run check:works-dist`: 成功。
- `git diff --check`: 成功。
- `dist/works/name-the-story-1min/index.html`: title、canonical、review linkを確認。robots/noindex文字列なし。画像は画面表示に`/works/media/name-the-story-1min/480.webp`、OG/Twitterに`/works/media/name-the-story-1min/1080.webp`を参照。両variantはdistに存在する。sitemapにもdetail URLがある。
- dist HTML SHA-256 `0d04da245c5912ea51041c9be160c22a12a20440f550e82067cc57db915c1251`。480.webp SHA-256 `9d870a5fe4bf0935296712871fc03ec0e5f98798eb5f76d9e2fac1260861ba4f`、1080.webp SHA-256 `fd099bb36bf41ae9ee273c2461924f8dd72811b5146ae50929be8f14076432bd`。

## GLM検証エラーとPlanGateレビュー

- 以前のGLM応答エラーは`stage=response`、`missing or unknown review field`、`hash_equal=false`、`schema_or_target_mismatch`として記録されている。失敗時のraw payloadが残っていないため、欠けたfield名や一つの原因には断定できない。
- 修復runnerはroot key、対象SHA、一つのJSON応答、Markdown wrapper禁止、tools off、2-step、600秒上限を明示する。今回のOpenCode/Z.ai GLM-5.4 PlanGate審査はtarget hash `8a6afd73d32899b55248ab614dd2930d7df9f79f933e58d419e5e59b4e99cd09`、実モデル`glm-5.4`、`review_received`、verdict pass、issues 0で成立した。
- Claude CLIは指定の`glm-5.3`を確認。PlanGate arch/diffとも`ok:true`、blocking 0。archはStructuredOutput schema errorの後に成功応答を受けたため`schema_repaired:true`。debug logに429/connection errorはなく、`rate_limit_detected`フラグはtoolUseId内の数字による誤検出。diffはschema repair後に成功した。advisoryのみの採否は以下。

| レビュー助言 | 採否と確認 |
| --- | --- |
| origin/mainが進んだ後のbase SHA再記録 | 採用。確認時刻とSHAをこの記録へ残し、commit/PR/mergeの各ゲートで再fetchする。現在はbase `6cbe0872af0444cd87087da366d98142e6ea34cc`。 |
| test:works失敗の記録先 | 採用。失敗した実行、原因、再実行結果をこのverification.mdへ記録する。初回frontend失敗はsandbox listen EPERM、再実行は成功。 |
| review packet外ファイルのsecret/PII確認ログ | 採用。送信packetと除外記録を分け、確認時刻と各packet file SHAを後段に記録する。 |
| GLM retry/停止点の記録先 | 採用。この節でerror分類、raw payload不在、修復runnerと成立証拠を記録した。 |
| preview後の公開状態に残るnoindex | 実測で解消を確認。draft previewはnoindex、published build HTMLにはnoindexがなくsitemapへ掲載。 |
| 既存件数テストのhunk限定 | 採用。`git diff -- scripts/work-import.test.mjs`はテスト名・期待値の2行だけ。 |
| 読者向け本文に不備が見つかった場合 | 不備は見つからず、改訂package本文を保持した。公開前に本文修正が必要な場合は停止し、PBIとレビュー対象SHAを更新する。 |

## 最終レビューと公開

- 送信packetは`pbi-input.md`、`plan.md`、`test-cases.md`、`src/content/works/name-the-story-1min.md`、`scripts/work-import.test.mjs`。`status.md`、この`verification.md`、dailyはpacket外。
- 2026-12-24 16:13:05 JSTにpacketの5ファイルをローカル確認。secret pattern、メールアドレス、絶対user-home pathの検出は0件。確認したSHA-256はPBI `f3c0ea1407b618f83542736af0a9ead8c036a985405c849c17c7a2fa2339e8fa`、plan `8f4e0cd2d39b1de0a79112f845828fe71f68c9c691bae2f4483d6441a70ee20d`、test-cases `3cba3466e7f3b0d4d60633a4360b9ff8608a28275ab58b3683f4ee7b67d379bb`、対象Markdown `497fd7d29a19c80e346d56263f4b2eeb94c3a253a256871ed4e3b5b0f9715300`、test file `1704ecf5cbd14dcd39e39d6981b39816c1abdbdbdfe1c27af8c741778b2d2d7e`。
- 集約review target hashは`77a47523e1e60a959bc7d5e5130d222a0583dcaef6420577be7a09ba00da29c3`。レビュー後に同じpacketを再prepareし、hash一致を確認した。
- OpenCode 2.4.2 / provider `zai-coding-plan` / GLM-5.4 highは`review_received`、pass、issues 0、elapsed 100.66秒。同じtarget hashを返した。unverifiedとして、receipt・画像・repository diff・CI/Pages等はpacketに含まれていないと指摘された。納品・画像・差分・コマンドの結果は上記ローカル証跡で確認し、CI/Pagesはまだ未実施。
- Claude CLIはactual `glm-5.3` lowでarch→diffを実行し、両phase `ok:true`・blocking 0。arch 36.62秒、diff 137.13秒、schema repairあり、timeout/rate limitなし。prompt SHA-256はarch `67a6f379483c8ac67c41ea44c2530ff7ddfc180473cf9a61f485d502c468ca4e`、diff `e391a0ced564fff41c152a80de86e2efa366e04aac58da49127d1d0a7c4332fa`。
- 最終レビューadvisoryはtest fileの変更hunk外にある既存余分な空行のみ。機能・scope検証を妨げず、今回の固定件数2行以外を変更しない制約に合わせてそのままにした。
- 2026-12-24のcommit直前再fetchでも`origin/main`は`6cbe0872af0444cd87087da366d98142e6ea34cc`。review target SHAは維持。PR/merge直前にもbaseとpacket SHAを再確認する。
- 未完了: commit/push、PR/CI、squash merge、Pages deployment、本番一覧/詳細/相互リンク/画像配信確認、post-deploy closeout PR。
