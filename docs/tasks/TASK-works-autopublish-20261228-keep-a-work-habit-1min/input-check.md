# Input Identity Check

Date: 2026-12-28 (rechecked after resumption)

The supplied seven-file delivery was SHA-256 checked after resumption and before the site-stage `works:import`. All seven matched the recorded delivery values. In the resumed worktree, the dry-run and import both passed. The imported item initially had `published:false`, which was confirmed in the fresh preview; after preview passed, only this item's `published` field was changed to `true`.

| File | SHA-256 | Result |
| --- | --- | --- |
| `列_続けたい工夫を選ぶ1分.png` | `6d236a26936bbe4663155cfe7e541dd42209b476ca596a33bcd0f76a52e79060` | match |
| `report.md` | `c6bed527a5538cc0c21337b3db67535a8e77418f559c8a5729bf956c42ce58b0` | match |
| `x-post.txt` | `2b4d5835d5538aba875ea3c6e222138ab99b4127caccb5aee2d8f4d0639395bb` | match |
| `sources.md` | `3acf4ae86df05b17e491584c99b5614940c8408193235729d955533b751604c0` | match |
| `frozen-spec.md` | `096509a6ad6fae7ee3b772f03774630980b06ab50e72d66cf173793aef998879` | match |
| `verification.md` | `fa4b63df32f6a9726a511e5cb24ddd3b5ced64299019559f8b7d90ccd805c151` | match |
| `site-work.json` | `275eb17f48f543b421f308b9bdb4dd518676bff6d44ee1818d3a8ceaedeae9b3` | match |

- Source PNG dimensions: 1080×1350.
- `site-work.json`: slug `keep-a-work-habit-1min`, title `続けたい工夫を選ぶ1分`, `published:false`, `relatedReview:retsu`, book title `列`.
- Base: `origin/main` `9d7a729f24618f313fbaef258f995eddf9f0dd3d`, including the recently published `phone-at-dinner-1min` work.
- Count check: `git ls-tree -r --name-only origin/main src/content/works | awk '/\\.md$/ {n++} END {print n+0}'` returned 50; `find src/content/works -maxdepth 1 -name '*.md' -print | wc -l` returned 51 after import.
- Taxonomy check: `rushed` and `work` are defined in `src/data/work-taxonomy.json` as `焦っている` and `仕事・働き方`.
- Base review `src/content/reviews/retsu.md`: published, `title: 列`, `bookTitle: 列`.
- New Markdown and PNG target paths did not exist on the new isolated base.
- `scripts/work-import.test.mjs` checked exactly 50 work Markdown files on the base; the new work brings the expected total to 51. The test name and expected count now say 51, and `npm run test:works` passed 35/35.
- On the resumed base, direct line review confirmed that `src/content/reviews/retsu.md` is published with title/bookTitle `列`; line 41 describes comparison-based reassurance, line 50 names work evaluation, and lines 65–69 ask whether the reader wants to join the line or only fears falling behind.
- The parent execution record confirms the seven-file inbox delivery, byte-match check, and successful `history.json` append before the site stage.
- The user explicitly requested site publication and production confirmation for this work. The parent execution record verified the required single-writer model and reasoning level for this site task.
- The text files in the supplied delivery were checked for absolute user paths, contact details, and common secret patterns; none were detected. Review packets use repository-relative paths and exclude unrelated production-job files.
- The `imageAlt` text is a scene description followed by the visible graphic's choice language. The same improvement question and rest/consult/stop options appear on the supplied PNG; the source JSON and image remain untouched.
- The imported asset is byte-identical to the supplied PNG; local build media is recorded separately in `status.md` because its WebP hashes cannot match the source PNG hash.
- The original dirty worktree and the prior 5001b07-based isolated worktree are preserved. The prior worktree contains incomplete uncommitted changes and earlier review/test artifacts; none of its test or final-diff review results are used for this resumed gate.

This is local input-check evidence. A reviewer receiving the text packet cannot independently read the inbox PNG or recompute hashes for files not included in that packet.
