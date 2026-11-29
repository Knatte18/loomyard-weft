# The landed-pair readopt subtest registers the Bolt replayer itself

`TestBattenIntegration_GoneTaskWorktree/ALandedPairIsRestoredFromItsArchiveTagAndReadopted` in `internal/battencli/readopt_integration_test.go` reconciles a run against origin.
That reconcile replays the Bolt records, which needs a replayer registered in the process.
The subtest registered none, so it passed only when a sibling test in the same binary had called `boardkit.InstallReplay` first.
Its siblings run in parallel, so the result depended on scheduling order.

The subtest now calls `boardkit.InstallReplay` itself, as its sibling `ARemovedPairBeforeLandFailsTheRunNamingTheCancel` already does.

## Evidence

- Before the fix, the subtest run alone failed every time with `fabricengine: no Bolt replayer registered`.
- Every other tier-1 test in `internal/battencli` was run with no replayer registered:
  the whole package with the registering tests skipped, and the rest of `TestBattenIntegration_GoneTaskWorktree` with its two replay subtests skipped.
  All of them passed, so no other test in the package has the same omission.

## Design decisions

- The fix registers the replayer in the subtest rather than in a package `TestMain`, matching how the package's other tests that reach a replay register it.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
