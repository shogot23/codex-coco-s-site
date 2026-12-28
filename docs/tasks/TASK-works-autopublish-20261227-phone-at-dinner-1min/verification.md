# Verification

## Base and source integrity

- Current base: `origin/main` `5001b07110539d3f8cbf6b6daeb5ab1b4372668a`, after PR #245. It contains 49 work Markdown files; this branch contains 50 after adding `phone-at-dinner-1min`.
- Delivery manifest SHA-256: `c62642f8fdb2d3d700be4d9f59b50348f9eb571f2490996f03d4d99c13ee013d`. Its seven recorded hashes match the input package; `cmp` is `true`.

| Delivered file | SHA-256 |
| --- | --- |
| `frozen-spec.md` | `69374421bd66f93a305629ee86b72adee279df80f612b53cc94c37b879d72d0b` |
| `report.md` | `5f5d9d189ed3319a29f14ec5a9bd3c7ceefd46546bddef99fdecbd8e0aad644a` |
| `site-work.json` | `af7a11bda9479d51ead9969461ed538ea33f837c3451d129a8427d46de9e8dea` |
| `sources.md` | `f975a6fa292390f89eeb6c9f5d61517b21b77246a864835edbe943f603a5bca4` |
| `verification.md` | `ec86a6f18e929139378209145ae783339773820ecf00d16991b55728016a7266` |
| `x-post.txt` | `22f7adb8acc83771944214722f05b0ce9cf1f3ac38b093b58ade0eada9f2e67d` |
| `帳の向こう_食卓でスマホをしまう1分.png` | `dee972ef5e0d3703f06224def2303115117cb5795c8cee8de9f1d1b6262f2b41` |

- The delivery record's `count=54` refers to the work history, not the seven delivered files or public work count. The history file SHA-256 is `e01d34ee78fc5b5aa53e7541f2afe6dd32cb720ba2bf55a27f8fceccc4e818c7`; it has 54 entries.
- The initial dry-run and normal import were completed on the pre-#245 base `37ed149331a4245c177108597ded261995669aa5`; `published:false` was checked immediately afterward. The retained record has no exact command timestamp. The resumed work after #245 does not repeat either import command.
- The PNG is 1080×1350. The imported asset is byte-identical to the delivered PNG and has the same SHA-256. The base has no collision for this slug or image.
- The published `帳の向こう` review matches `relatedReview`, title and book. The review template derives the reciprocal work link from that relation.

## Reader copy and source

- The public work starts from the worry of missing family conversation while notifications attract attention. The one-minute action remains optional; stopping, resting or consulting someone remain available.
- The work uses the author's first-person published review as its book connection. The at-home one-minute adaptation is described as untested and distinct from the restaurant study.
- Dwyer, Kushlev and Dunn's 2018 article (DOI [10.1016/j.jesp.2017.10.007](https://doi.org/10.1016/j.jesp.2017.10.007)) describes a field experiment with over 300 community members and students sharing a restaurant meal with friends or family in the publisher's [Elsevier article page](https://www.sciencedirect.com/science/article/pii/S0022103117301737). The full paper reports 304 participants. It also distinguishes the phone conditions and survey methods. The public copy preserves those limits and does not claim that phone placement alone caused the result.
- The publisher listing and study source were checked against the supplied package. The copy does not claim that this short home adaptation improves family conversation or relationships.

## Latest-base preview and verification

- After the #245 rebase and current PlanGate pass, the target work alone was temporarily set to `published:false`. `npm run test:works-preview` then passed 112 tests across Desktop Chromium and Mobile Chrome. The test confirmed list/detail visibility, image loading and ratio, numbered steps, research limits, noindex preview state, and work→review→work navigation.
- The preview review confirmed the supplied infographic and readable copy on desktop and mobile. After preview passed, only this work's `published` field was restored to `true`.
- `npm run test:works`: 35 passed, including the 50-file reader-copy guard.
- `npm run verify:frontend`: lint, typecheck and build passed. Astro reported 0 errors, 0 warnings and 0 hints. Full E2E: 169 passed, 7 skipped by existing project conditions.
- `inbox/daily/2026-12-27.md` records the earlier 167-pass E2E run against the pre-#245 base. The 169-pass result above is the distinct current-base rerun against `5001b07110539d3f8cbf6b6daeb5ab1b4372668a`; both records describe their run accurately.
- `npm run check:works-dist`: passed with draft exclusion verified.
- Build output contains `/works/phone-at-dinner-1min/`, the review page, the reciprocal review-to-work link and 50 work entries. The detail page links back to the published review. There is no `noindex` directive or internal absolute path in these production HTML files.
- The detail page's shared image is `/works/media/phone-at-dinner-1min/1080.webp`; the page references 480×600 and 1080×1350 WebP work media. Both files are present in the build.
- The first sandboxed preview attempt could not bind to local port 4327 (`EPERM`). No listener occupied the port. The same command passed with the authorized localhost-only execution permission.

## Review gate

- PlanGate passed on the updated 49→50 plan with both required CLI/model legs. Full review artifacts and hashes are kept outside the PR diff.
- The current final diff and the PR's merge-before review remain required after the remaining task records are fixed.

## Release state

- PR #246 must be updated to the rebased branch and pass CI. Squash merge and Pages production verification are pending.
