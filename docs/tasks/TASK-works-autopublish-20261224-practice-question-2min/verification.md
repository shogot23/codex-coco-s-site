# Verification

## Input and Import

- Current input: 2026-12-24 remake only. `site-work.json` SHA-256: `bf46d29e77d646837a47f5a9c86dfbbae1cf39a81394782f3a429f7545d8d09b`.
- Delivery record: all seven listed files matched their recorded SHA-256 and `cmp` checks before site import. `shasum -a 256` on the delivery and imported source PNG returned `6d7be07c00beb20b831b41bc84bcb9ff992f1cbb48f1d4c8a280fa360392446e`; `sips -g pixelWidth -g pixelHeight` returned 1080×1350.
- Studio provenance distinguishes the infographic from the separate Coco character-reference image. SHA-256 `860dc222102edbbbb988e3ae781ceb5cb4ac9dd96cb4d5bfba5dcecb403bf721` belongs to that character reference, not the infographic. The generated infographic master was 1122×1402 (`0fb245a3bdaaa7d85ef770ae9d7582b8a5fe49978676e9033e05418919d9fe49`) and was scaled without crop to the final 1080×1350 delivery PNG (`6d7be07c00beb20b831b41bc84bcb9ff992f1cbb48f1d4c8a280fa360392446e`); the site imports this exact delivery PNG by byte match.
- `npm ci`: passed.
- `npm run works:import -- <12/24 site-work.json> --dry-run`: passed. The expected target paths were returned and the dry run did not write content.
- `npm run works:import -- <12/24 site-work.json>`: passed. It added `practice-question-2min.md` and `practice-question-2min.png`; the imported image matches the delivery PNG by `cmp` and SHA-256. Initial content state was `published:false`.
- Import metadata checks: title, slug, related published review, taxonomy IDs, source URLs, and target path all matched the supplied current input. Both target paths were absent before import.

## Draft Content and Preview

- The draft list entry names the concern as a work mistake carried into the evening and previews a concrete possible next step while retaining rest as an option.
- The detail, image, and steps align: name one small mistake, add the question “ここで練習できることは？”, then try one adjustment or stop. The email attachment example is framed as an example; it does not claim the author performed the exercise.
- `image-ocr-evidence.txt` transcribes the visible image text. It matches the list/detail alt and order: mistake, question and Coco's blank-answer permission, then attach first or end blank.
- The book connection remains in the author's voice. Research about interpreting COVID-era photos is distinguished from this short adaptation, whose effect is explicitly untested. The copy allows stopping, resting, or consulting someone if distress or self-blame increases.
- `npm run test:works-preview`: passed 106/106 in desktop Chromium and Pixel 7 projects. This included list visibility, target detail/image, related book links and reciprocal review link, image loading/aspect ratio, `noindex, nofollow`, step navigation, accessibility, and no horizontal overflow.
- Inspected original-size screenshots: `test-results/works-practice-question-2min-chromium.png` and `test-results/works-practice-question-2min-mobile-chrome.png`.

## Test Count

- The base worktree had 46 Markdown files and the assertion expected 46. After adding exactly one target article, the first `npm run test:works` run failed only with `47 !== 46` in the fixed-count test.
- Updated only the fixed-count test name and expected value to 47 at the initial base. Reruns before and after `published:true` passed 35/35. No other test expectation or coverage changed at that stage.

## Latest Base Integration

- During PR #243 review, `origin/main` advanced through PR #244 from `6cbe0872af0444cd87087da366d98142e6ea34cc` to `abf6fb7d2c56233b018150dfae1b93cd70af7677`. PR #244 added the separate `name-the-story-1min` work, bringing the latest base count to 47.
- Integrated `origin/main` into the isolated publication branch with a history-preserving merge; no rebase or force-push. This PR still adds only `practice-question-2min` relative to the new base.
- Updated the fixed-count test name and expectation from 47 to 48, adding only this PR's one work to the verified latest base. Post-integration `npm run test:works` passed 35/35; desktop/mobile works preview passed 108/108; `npm run verify:frontend` passed with 165 E2E and 7 skipped; `npm run check:works-dist` passed.

## Published Build

- Changed only `published:false` to `published:true` after draft content and both responsive previews passed review.
- `npm run verify:frontend`: lint passed; typecheck reported 0 errors, warnings, or hints; build passed; E2E passed 163 with 7 skips and 0 failures.
- `npm run check:works-dist`: passed.
- Build output includes `dist/works/practice-question-2min/index.html`, the work in `dist/works/index.html`, reciprocal link on `dist/reviews/jinsei-ga-kawaru-saikyo-no-shukan/index.html`, and `dist/works/media/practice-question-2min/480.webp` / `1080.webp`.
- Detail HTML has canonical `https://shogot23.github.io/codex-coco-s-site/works/practice-question-2min/` and no `noindex` robots directive. Open Graph and Twitter images use the optimized 1080 WebP.
- Optimized image SHA-256: 480 WebP `74918b3c19876126bda81a26d147536f3986bd5622a65859d780dfd86747b1ad`; 1080 WebP `cb1f9d691a2e9b71da7c886b55f0e19afa6a5935d561596672f6d0b69f09712d`.

## Release Gates

- Latest fetched `origin/main` is `abf6fb7d2c56233b018150dfae1b93cd70af7677` (#244). The base update is integrated into the branch; the post-integration head requires fresh review and CI.
- PR #243's earlier CI passed before the base advanced. Post-integration review/commit/push/CI, squash merge, Pages, and live production checks remain pending.
