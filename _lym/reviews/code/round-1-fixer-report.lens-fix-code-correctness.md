```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fixer changed.

One finding.

**LOW**: `docs/benchmarks/test-cut-landing-fabric.md`, Deleted tests, fabriccli part, against the new `TestRemover` rows from F2.
The record still reads as though `TestRemover` has no reconcile-error row: it says "the rows of the verdicts, the reconcile error and the gone worktree: the `TestRemoveVerdict` rows in `internal/fabriccore` hold them".
It also lists the remaining rows as holding only "the gate exemption around the call order and the settling's wiring".
The table now has `ReconcileErrorRefusesWithNoTeardown` and `LocalReadErrorRefusesWithNoTeardown`, so both lines are stale.
The header of `internal/fabriccli/remove_test.go` likewise does not mention that a refused read stops the teardown.

No other findings in the changed code:
- **F2:** both new rows failed with the refusal return removed.
- **F3:** the indexing of 8 writers is in bounds, and the tier 1 run passed.
- **F7:** `verifygate.go` sets `TiersListed` only for a non-empty tier list, and the new row failed under the old `TopTier > 0` case.
- **F8:** `BisectionCulprit` returns `BisectEndSpent` only when `Spent >= FixAttempts` (`internal/landingcore/queue.go:293`), so `NextFixStep` gives the same answer as the old inline rule.
- **F9:** `errors.Is(nil, ...)` is false, so dropping `err != nil &&` changes nothing.

Throwaway repositories created: none.

Tool calls:
- One `grep` and `sed` call, reading `BisectionStep` and the body of `PathOwnership`, because my context held neither.
