# Merge or drop redundant tests in the heaviest packages

`test-prune-heavy-packages` · Task · enhancement, testkit, gate

Depends on: [`gate-package-ratchet`](design-gate-package-ratchet.md)

Every test rule judges only the tests a diff adds or changes, so tests already in the tree are never revised, and the gates have grown heavy again.
`internal/fabricengine` ran its full suite in under 20 s after the restructuring, down from about 2.5 min, and now runs over 60 s in a whole-tree finalize call on Neve.

Take the heaviest packages, `internal/fabricengine` first, ranked by their package times in the tier run records and `lym gate report`.
In each, merge narrow tests into broad ones, drop tests whose coverage another test already holds, and move slow tests to a later tier, as `PATTERN-test-speed` asks.
The run stops once `internal/fabricengine` runs within 30 s on Neve and the next two heaviest packages within the 60 s budget.