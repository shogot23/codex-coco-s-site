# Test Cases

## Task

- task-id: TASK-works-autopublish-20261130-place-name-question-2min
- related plan: plan.md

## Must Check

- [ ] 隔離worktreeは開始時にcleanでHEADが最新origin/mainと一致し、元worktreeの差分を持ち込まない。再開時は本taskのdraft記事・画像とtask記録のみを許容し、最新mainとの差分を確認する。
- [ ] PlanGateはlatest mainのOpenCode / GLM-5.4規約を反映し、前回Claude / GLM-5.3レビューを新ゲートの代替として扱わない。
- [ ] review.py prepareの対象パス・本文・SHAをローカルで確認し、承認済みのPlanGate・公開規約抜粋・対象copy/diff・関連テスト結果の範囲だけをOpenCode / GLM-5.4へ送る。
- [ ] 初回PlanGate合格後のdry-run/import/preview済み。今回のPlanGate追補reviewが専用ランナーで成立し、provider/model/sessionとhashが一致してblocking 0を確認するまで、固定件数testの編集と公開フラグ更新を行わない。
- [ ] delivery-proof.jsonの7点（PNG、report.md、x-post.txt、sources.md、frozen-spec.md、verification.md、site-work.json）のSHAが一致し、PNGはb7b68a1f994335bc33ca1e05ab6eda969af1fde0653911f584f209c2f36cac83。
- [ ] 書名・著者・公開review ID/titleが正確に一致し、taxonomyのmood/concernが有効。
- [ ] slug・assetに既存衝突がない。
- [ ] dry-run成功後、通常importはpublished:false、assetは入力PNGとbyte一致。
- [ ] previewはWORKS_PREVIEW=1とAstro devの両方を有効にし、127.0.0.1:4327に限定して起動する。最新mainの#233追加後にdesktop/mobile一覧で対象cardと順序を再確認し、詳細で画像・alt・本文・手順・出典・関連reviewを確認する。全previewページがnoindex。
- [ ] 公開コピーが本人目線で、AIや第三者の審査事情を含まず、本人の読後感の根拠を保つ。翻案、研究条件・限界、短縮版の未検証を明示する。
- [ ] 読者の悩み→本の問い→見方が変わる余地→選べる小さな一歩（読む・後で聞く/相談・休む・終える）が一覧・本文・振り返りにある。
- [ ] preview確認後、追補review合格を確認してから固定件数テスト名とassert期待値のみを38→39に変更し、その後対象のpublishedだけをtrueにしてtest:works → verify:frontend → check:works-distを実施する。後続検証またはClaude/GLM-5.4 review失敗時はfalseに戻してcommit/PR/merge前に停止する。
- [ ] test:works、verify:frontend、check:works-distが通過する。
- [ ] `npm run test:works` の固定件数チェックを確認する。最新origin/main 455f7a0では38件、対象draftを含む隔離worktreeでは39件。GLM-5.4 PlanGate review合格後に限り、`scripts/work-import.test.mjs` のテスト名とassert期待値だけを38→39へ更新し、ほかのtest行を変えず35/35通過を確認する。
- [ ] 公開後に一覧・詳細・reviewとの相互リンク・共有画像・配信画像を実URLで確認する。
- [ ] published:true変更後に検証またはreviewが失敗した場合はfalseへ戻して未mergeのまま停止し、scope外差分・blocking review・検証失敗の証拠と再開地点を親へ報告する。

## Command Checks

- [ ] npm run works:import -- <absolute site-work.json> --dry-run
- [ ] npm run works:import -- <absolute site-work.json>
- [ ] npm run test:works
- [ ] npm run verify:frontend
- [ ] npm run check:works-dist

## Manual Checks

- [ ] Desktop preview: work list/detail and review link.
- [ ] Mobile preview: viewport changed in same browser, layout and destinations.
- [ ] Read copy against brand's four public checks and evidence scope.
- [ ] Pages output: list/detail/review reciprocity, sharing image and optimized image.

## Out Of Scope

- X / Instagram posting, new image generation, editing source inbox, other works, unrelated UI or tests.
