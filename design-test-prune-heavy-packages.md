# Merge or drop redundant tests in the heaviest packages

`test-prune-heavy-packages` · Task · enhancement, testkit, gate · draft

Depends on: [`lymnet-module-base`](design-lymnet-module-base.md), [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`gate-package-weight-study`](design-gate-package-weight-study.md)

Every test rule judges only the tests a diff adds or changes, so tests already in the tree are never revised, and the gates have grown heavy again.
`internal/fabricengine` ran its full suite in under 20 s after the restructuring, down from about 2.5 min, and now runs over 60 s in a whole-tree finalize call on Neve.

Idea: take the packages in the order `gate-package-weight-study` ranks them, and in each merge narrow tests into broad ones,
drop tests whose coverage another test already holds, and move slow tests to a later tier, as `PATTERN-test-speed` asks.