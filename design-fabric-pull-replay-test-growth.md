# Cut the fabric test code that fabric-core-pull-replay grew

`fabric-pull-replay-test-growth` · Task · enhancement, fabric, testkit

Depends on: [`fabric-core-add-clone`](design-fabric-core-add-clone.md), [`fabric-core-records-guards`](design-fabric-core-records-guards.md), [`keep-landed-run-records`](design-keep-landed-run-records.md)

## Seen (2026-11-30)

The decision record of the fabric restructure has every part shrink the fabric test code it touches (added entry "The restructure cuts fabric's test code, it does not only move it").
Part `fabric-core-pull-replay` grew it instead: over its review range the test files of the three fabric packages add 1928 lines and delete 1604, a net of +324, mostly `internal/fabriccore/pull_test.go`.
Its round-1 cut of duplicate Bolt pull cases did not change the sign.
The orch accepted round 2 at the perch's hard cap with this BLOCKING finding (`fabric-test-code-net-growth`) open, since an accept was the only outcome left.

The part landed as `07b2df8e6`.
Its change description gives a net of +162 lines: `internal/fabricengine` -1221, `internal/fabriccore` +1315 and `internal/fabriccli` +68.
It also says the engine's reconcile test files have not been checked whole for duplicates.

## Idea

Cut the pull, hubpull, replay, bolt, reconcile and related tests in `internal/fabricengine` and `internal/fabriccore` until that part's net is negative,
by the record's rule: keep a test only where it alone guards a rule at the lowest tier that can check it, and delete duplicates and the same rule tested at several tiers.

The change description of `07b2df8e6` lists under "To check by hand" the engine and real-hub assertions given up with deleted tests. The cut checks each one: it keeps a guard at the lowest tier that can hold it, or the drop stays stated in the cut's own change description.
