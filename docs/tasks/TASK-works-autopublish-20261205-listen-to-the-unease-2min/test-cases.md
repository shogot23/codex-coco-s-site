# Test Cases

## Task

- task-id: TASK-works-autopublish-20261205-listen-to-the-unease-2min
- classification: publish/dev-critical

## Must Check

- [ ] isolated branch starts clean at latest `origin/main`; dirty main remains untouched.
- [ ] all seven source deliverables match the supplied SHA-256 values; JSON remains `published:false`.
- [ ] target slug and asset do not exist; review is published and the book title matches exactly; taxonomy IDs are valid.
- [ ] dry-run succeeds before ordinary import; imported image matches source bytes and imported Markdown remains draft.
- [ ] localhost:4327 preview works with noindex; desktop and mobile list/detail, image, steps, sources, and related review link work.
- [ ] public copy stays in user's voice, excludes AI/third-party perspective, distinguishes adaptation from study, and states the short version is unvalidated.
- [ ] reader flow links a concrete worry to room for another view and a selectable next step, including rest/consultation/stopping.
- [x] after draft import and desktop/mobile preview, recheck prepublication gates, set only this work to `published:true`, then run `test:works`; stop at any failure.
- [x] if `test:works` fails only on a fixed item count, stop, record the failure, and prepare a minimal PlanGate addendum; parent approved the exact two-line correction before editing the test.
- [x] fixed-count failure reproduced: 34/35 pass, actual 40 vs expected 39 at `scripts/work-import.test.mjs:190`; parent approved changing only the test label and expected count 39→40; rerun `test:works` before proceeding.
- [x] required current reviews have actual model/session/output evidence, zero blocking items, and approved target hashes before commit/PR/merge.
- [x] `test:works`, `verify:frontend`, and `check:works-dist` pass before PR.
- [ ] CI and Pages succeed; published list/detail, reciprocal review links, share image, and optimized HTML image reference are verified at live URLs.

## Out Of Scope

- X/Instagram posting, image/source redrafting, historic works, unrelated changes, or review egress beyond explicit approval.
