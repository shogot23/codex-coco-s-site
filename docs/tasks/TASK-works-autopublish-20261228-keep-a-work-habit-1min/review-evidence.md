# Review Evidence

## Resumed PlanGate Review

- Review date: 2026-12-29 UTC.
- User-authorized external scope: this work's manuscript, image prompt, site JSON, verification material and publication changes, after secret and personal-information exclusion. The approval was recorded in the conversation on 2026-12-28; its exact minute was not available in the task record.
- Sanitization: the review copies of `sources.md` and `frozen-spec.md` omit the public account URL. The affiliate purchase URL was excluded. The PNG bytes, social post and unrelated production files were excluded.
- Packet SHA-256: `202a17d9d86af462a31394a64d2eec24123af5c385f0fa38216bf8f3bc537443`.

| Reviewer | Actual model / effort | Evidence | Result |
| --- | --- | --- | --- |
| Claude CLI | `glm-5.3` / low | 29.74 s; 2 StructuredOutput dispatches, 1 schema repair; session identity is retained in the private execution artifact | `review_received`, `ok:true`, 0 blocking, 4 Low advisory |
| OpenCode | `zai-coding-plan/glm-5.4` / high | 298.81 s; session identity is retained in the private execution artifact | `review_received`, `pass`, 0 blocking, 2 Low advisory |

Both reviewers assessed the resumed PlanGate packet. The earlier 5001b07-based review and test results were not used for this resumed gate.

## Advisory Handling

- Input identity: the external reviewers could not recompute hashes from the sanitized text packet. The original seven files were rehashed after resumption and before `works:import`; the results are in `input-check.md`. The resumed site import had not run at that point.
- Review source lines: the new worktree's `retsu.md` was directly checked; its title and bookTitle are `列`, it is published, and lines 41, 50, and 65–69 support the stated comparison question. The confirmation is in `input-check.md`.
- Parallel work check: the plan now says this is one sequential single-writer task with no independent parallel subtask.
- Published-state dist check: the plan now states that `check:works-dist` must pass while this work is locally published, before commit.
- Production media bytes: test cases distinguish the original PNG SHA-256 from the optimized WebP files. They require comparing local `480.webp` and `1080.webp` bytes with the served versions and checking that HTML references and display are correct.

The advisories were nonblocking. These clarifications do not expand the work beyond the new item, its two fixed-count test lines, and task records.

## Final Site Diff Review

- A first text-only packet (`765067234655285827ee05ab9c2baa276ae2f656bf77969f91d3f597da22c8b2`) received Claude `glm-5.3` arch and OpenCode `zai-coding-plan/glm-5.4` pass results with 0 blockers. Their remaining evidence gaps concerned the omitted PNG, source context, and inability to inspect the actual change set. It was superseded by the packet below; its result was not used as the final diff gate.
- Final sanitized packet SHA-256: `471f5dcd0158db5f44019604c648bc1608b78cc23283bc73f4b031102a6aafb5`. It included the exact staged text diff and manifest, source and taxonomy summaries, local check evidence, and all changed text files. It omitted PNG bytes and private session identifiers.

| Reviewer | Actual model / effort | Result |
| --- | --- | --- |
| Claude CLI, diff phase | `glm-5.3` / high; 70.17 s; 2 StructuredOutput dispatches, 1 schema repair | `review_received`, `ok:true`, 0 blocking, 2 Low advisory |
| OpenCode | `zai-coding-plan/glm-5.4` / high; 216.94 s | `review_received`, `pass`, 0 issues |

- The Claude advisories note the repository's existing fixed-count test pattern is manually coupled to the work directory and that exact-slug presence should be closed by the planned production URL check. The minimal 50→51 test change remains within the approved scope; the exact slug and reciprocal review link are still required live checks.
- OpenCode returned unverified notes because it could not independently inspect the omitted image bytes, local repository, external DOI, test process, or later deployment. The source PNG hash/dimensions/byte match, taxonomy, review lines, importer result, local tests, and dist output were checked in this worktree and are documented above. PR, CI, merge, Pages and production remain pending at this point.
