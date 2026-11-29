# Register the Bolt replayer in the landed-pair readopt subtest

`TestBattenIntegration_GoneTaskWorktree/ALandedPairIsRestoredFromItsArchiveTagAndReadopted`
in `internal/battencli` reconciles against origin, which replays the Bolt records,
but it did not register a replayer itself.
It passed only when another test in the same binary had made the process-wide registration first,
so the result depended on scheduling order, and run alone it failed every time with `no Bolt replayer registered`.

The subtest now calls `boardkit.InstallReplay(t)`.
No production code changes.

Closes #310

The other tier-1 tests in `internal/battencli` were checked for the same omission:
each passes with no replayer registered by another test.

No regression test is added.
The defect is an order dependence inside this subtest, and running the whole of `TestBattenIntegration_GoneTaskWorktree`
can hide it, because a sibling may register the replayer first.
Running the subtest alone is what shows it.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
