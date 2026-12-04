# Necessary repository excerpts for this PlanGate review

## Current base and authorized test scope

- Current base: `origin/main` / `455f7a0edf340bf6c9c66abb79039f1b901b383e`, PR #233 `role-model-second-look-2min`.
- That commit's current works collection and guard expectation are both 38. The existing unpublished target draft adds one Markdown file; the current worktree has 39.
- The previously reviewed preview predates PR #233; the main commit adds a new public work card, so desktop/mobile target-list placement must be checked again on this latest base. Prior detail/copy checks remain evidence for unchanged target content only.
- Current `npm run test:works`: 35 total, 34 pass, 1 fail. Only failure: `scripts/work-import.test.mjs:188-190`, actual 39 versus expected 38. Target frontmatter remains `published: false`.
- Test excerpt at `scripts/work-import.test.mjs:188-190` on the latest base:

  ```js
  test('all 38 current work Markdown files pass the narrow reader-copy guard', async () => {
    const names = (await readdir('src/content/works')).filter((name) => name.endsWith('.md'));
    assert.equal(names.length, 38);
  ```

- Current test result: `npm run test:works`, exit 1; 34 pass / 1 fail of 35. The failure is only `39 !== 38` at line 190.
- Explicitly authorized source change after PlanGate review: only test name `all 38 current work Markdown files...` → `all 39 current work Markdown files...` and numeric assertion `38` → `39`. No other source, fixture, PR #233 file, or test change.
- After the PlanGate review passes, apply those two test-line changes before flipping the target's `published` field to true; then run `test:works` → `verify:frontend` → `check:works-dist`. On a failure, revert only the target published flag to false and stop.

## Public target copy under review

File: `src/content/works/place-name-question-2min.md` (new draft, image omitted).

The Markdown file itself is included as a separate review artifact. Image bytes are excluded.

Title: 町の由来をたずねる2分

Book: ハヤブサ消防団 森へつづく道

Worry: 見慣れた道を通り過ぎるばかりで、暮らす町のことを考える余裕がない。

Connection: 『ハヤブサ消防団 森へつづく道』を読んで心に残ったのは、町の過去をたどると見慣れた景色が違って見えることでした。いつもの道にも、そこで暮らした人の記憶が重なっているのかもしれません。その読後の問いから、身近な橋や道の名前をたずねる時間を考えました。手順は、私たちの暮らしで試せるように考えた翻案です。

Evidence limits: 大学生135人が短文18本について自分で質問を考え、用意された回答を選んで読む実験では、質問の数や内容と、回答の閲覧や後の想起に関連がありました。今回のワークでは身近な場所を一つ選び、問いを一つ書き、答えの探し方も自分で選びます。この短縮ワーク自体は未検証です。

Next step: 身近な橋や道の名前を一つ選び、由来の問いを残す。後で調べる・人に聞く・休む・終えることも選べる。

Description: いつもの道を通り過ぎる日に。身近な橋や道の名前を一つ選び、由来について短い問いを残します。

Image alt text: 小さな橋と森のそばで、両前脚を交差して伏せたココちゃんが橋の親柱を見る。橋や道の名前を選び、由来の問いを書いて次の一歩を選ぶ2分間の図解。

Completion: 由来について一つ問いを残せたら、そこで終えて大丈夫。何も浮かばない日は、メモを閉じて休んでもかまいません。

Reflection question: 次に通ったとき、この場所のどこに目が向きそうですか？

Safety: 身近な場所の由来に関心を向けたい成人向け。移動中は作業をせず、帰宅後など安全に落ち着ける場所で。答えが探しにくい、資料で説明が分かれる、負担を感じるときは、そこで終えられます。

Sources: 集英社の商品ページ（ISBN 978-4-08-770063-3）、集英社インタビュー、Kedrick et al. (2023), DOI 10.1111/cogs.13253. The work notes that the study outcome is association and that this 2-minute adaptation is untested.

## AGENTS.md

Source: AGENTS.md lines 14, 18-28, 106.

14: This repository applies glm-review instead of the old shared-gate reference; read the skill before starting.
18: Before implementation, check docs/parallel-dev-config.md and declare the files and intent.
19: Confirm the worktree is clean before starting.
20: Do not commit directly to main; use a branch and PR.
21: Change only the requested scope.
24-28: Lightweight PlanGate records task intent and checks; create pbi-input.md, plan.md, and test-cases.md before implementation. Do not change code before plan.md approval.

## docs/parallel-dev-config.md

Source: docs/parallel-dev-config.md lines 14-21, 32-35.

14-21: frontend/public UI, src/public/tests, design doctrine, external-sharing operational documents, and production/config/test infrastructure are publish/dev-critical.
32-35: frontend changes follow lint, typecheck, build, and e2e checks; publish/dev-critical changes and commit/PR/merge require glm-review using OpenCode GLM-5.4. Confirm send permission, a valid review, and resolved blocking issues before proceeding. If permission or review validity is missing, treat as unreviewed.

## docs/works-publishing.md

Source: docs/works-publishing.md lines 5, 9, 11, 41-47, 51.

5: The user gives continuing approval for the same scheduled gpt-6-luna execution to publish newly completed works after all production checks pass; works completed before that setting are excluded.
9 and 11: Public copy uses the author's voice, distinguishes personal reading from source-backed claims, separates adaptation from quotation, preserves research limits and the untested-short-version notice, and receives the four human checks.
41-47: Validate the referenced book/title, required fields, image size, paths, and collisions; import as unpublished; preview only on loopback:4327 with WORKS_PREVIEW=1 and Astro dev mode; check the draft on desktop and mobile; stop on collision or mismatch.
51: After preview and the continuing approval, publish only the target item's published flag, run test:works, verify:frontend, check:works-dist, and Claude review, then use PR/CI/squash merge and verify the Pages output. This older guide says Claude review, while the later parallel-dev-config excerpt requires OpenCode GLM-5.4 for the current review gate.
