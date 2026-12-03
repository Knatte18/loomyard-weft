# Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md

`fabric-redesign-measure` · Task · research, docs, fabric · starting · Worktree-Create

Decision record: [Sketch](decision-fabric-redesign-measure.md)

Depends on: [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: fabric-tests-flows' landing commit as D1's before side and this part's parent tip as the landed tree; the broad tests' counting-run switch; the trace2 method and `LYM_FIXTURE_GIT` marker of `docs/research/speed/fabricengine-spawns-2026-11-09.md` and `docs/research/speed/fabric-core-remeasure-2026-12-01.md`; D1's line targets of about 22,000 engine and about 44,000 fabric lines
Delivers: the D1 report: fabric's and the engine's production lines with the git client packages' net growth, the engine's top-level tests, the builder call total, the median of three engine tier1 package times with both sides measured in one session, and the top-level git processes per verb call from per-call trace2 directories with fixture processes left out and detached children counted toward their call, pull's and push's fetches per side among them, each against its target
Exports: docs/research/speed/fabric-engine-redesign-2026-12.md

The part changes these packages:

- docs/research/speed (about 300 changed lines)
