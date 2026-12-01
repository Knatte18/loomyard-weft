# Collapse fabricengine scenario tests to one per action kind and flow shape

`fabric-engine-tests-collapse` · Task · enhancement, fabric, testkit, gate · draft

Depends on: [`split-slow-test-packages`](design-split-slow-test-packages.md)

## Seen (2026-12-01)

The fabric restructure's record (D6) asked the engine's real-repository tests to collapse to one `tier1` test per action kind and one seam test per flow shape, with a 50% cut in fabric's `tier1` time (D10).
That was not built: each part kept engine scenario tests for "the rule each alone guards", and the core's rule tests were added beside them.
`internal/fabricengine` still holds 499 tests, 377 of them building hubs through hubforge or gitkit (2 205 builder calls, 261 of them `hubforge.CopyHub`).
`internal/fabriccore` has 83 tests with about 1 450 table rows and no git.
`docs/research/speed/fabric-core-remeasure-2026-12-01.md` measured fixture git processes down 16% and fabric `tier1` time down 35%, short of the half.

## Operator decision (2026-12-01)

Fabric is to be cut: its run time, its tests above all, must come down.

## Idea

Delete every engine scenario test whose rule a `fabriccore` row now covers, keeping about one real-repository test per action kind and one per flow shape, as D6 asked.
Then cap hubforge and gitkit builder calls in `internal/fabricengine` with a test, so new engine tests do not regrow the suite.
