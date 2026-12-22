# Verification record

## Input and import

- Confirmed the input JSON SHA-256 is `44dedeeee35a06cfb00bc0e6dc81f5fce2e41088711e854b1954eac75907acf6`.
- Confirmed the delivered PNG SHA-256 is `612f25b624c3824a715d9ada2181daa6e69014ea388c1f9f2dc793000dbbf539`, dimensions are 1080×1350, and the imported asset is byte-identical (`cmp` passed).
- On the latest main baseline, measured 45 Works Markdown files and verified the target slug and image path were absent. Dry-run and normal import both passed; the normal import added only this article and image and kept `published: false`.
- After import, measured 46 Works Markdown files. Updated only the fixed-count test title and expectation in `scripts/work-import.test.mjs` from 45 to 46 before running `test:works`.

## Source and reader-copy review

- The publisher listing supports the exact book title and the description of its HIIT focus: <https://kanki-pub.co.jp/pub/book/9784761274252/>.
- Cross-checked the systematic review’s scope and duration against the PubMed abstract and full text: <https://pubmed.ncbi.nlm.nih.gov/35742582/> and <https://www.mdpi.com/1660-4601/19/12/7337>. The public note describes the study’s planning methods and broad 1-week to 14-month evaluation periods. It makes no claim that the imagined-walk one-minute adaptation has been tested.
- Confirmed the related review is published and the title matches `世界一効率がいい 最高の運動` exactly.
- Four-point reader-copy check passed: the text stays in the author’s first-person voice; it contains no AI research or third-party-review narration; the book’s HIIT description is separated from the author’s everyday adaptation; the study scope and unverified short version are clear. The small action is optional and includes rest, consultation, or stopping. The safety note says to stop if imagining a person is painful and not to walk when unwell.
- Confirmed the article, image alt text, and all three steps describe the delivered image and its `誰と、いつ、どこまで？` prompt.

## Local preview

- Ran `npm run works:preview` on localhost with preview/noindex mode.
- Desktop list showed 46 entries. The list uses ascending slug order; the target was display number 45 of 46, immediately before `why-i-chose-this-book-3min` at number 46. Desktop detail showed the correct title, image, alt, three steps, source URLs, evidence and safety notes, and the related review link.
- At 390×844 mobile viewport, visually checked the list entry and detail. The 4:5 illustration shows Coco hopping from the front entrance along a flower-lined path toward a bakery, with the three steps and `誰と、いつ、どこまで？` prompt visible. The entry was 358 px wide in a 390 px viewport; `documentElement.scrollWidth` was 390. Detail image loaded (366×458 CSS pixels), title and instructions remained readable, and no horizontal overflow appeared.
- Preview pages reported `robots: noindex, nofollow`.

## Publication and remaining gates

- Following the passing preview, changed only this article’s `published` field to `true` under the continuing authorization for this newly completed work.
- The fixed-count update is limited to its test title and expected count, 45→46; no other existing article, image, or test changed.
- `npm run test:works`: passed, 35/35.
- `npm run verify:frontend`: lint, Astro typecheck (0 errors, warnings, hints), build, link/integrity/performance/Works dist checks, and E2E passed. E2E: 161 passed, 7 skipped; the new work/book round-trip passed on desktop and mobile. The first sandbox attempt could not bind the localhost E2E server (`EPERM`) before tests started; the same command passed when retried with localhost permission.
- `npm run check:works-dist`: passed separately. `git diff --check`: passed.
- Inspected built HTML: list/detail and review/work cross-links exist; detail contains the exact title, image alt, three ordered work steps, and publisher/PubMed URLs. Optimized WebP output is 480×600 (116,044 bytes) and 1080×1350 (476,790 bytes).
- Pending: final Claude GLM-5.3 and OpenCode GLM-5.4 reviews, commit/PR/CI/merge, Pages deployment, and production URL/media verification.
