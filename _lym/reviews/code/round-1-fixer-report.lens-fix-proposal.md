```yaml
lens: fix-proposal
outcome: reported
```

Task: I challenged the reviewer's proposals that were fixed as proposed (F1–F4), looking for cases where a proposal is wrong or breaks something.

1. **MEDIUM**: `_lym/landing/summary.md`, the whole-tree design bullet's new sentence "The cost ratchet judges these cases the same way, though it also records nothing outside a hub or for copies and checkout calls."
   This states behaviour the code does not have.
   - For watched skips and tool skips, the ratchet still judges the run: `checkCosts` calls `overruns` over all of `result.packageTimes` and writes `PackageCosts`. Only `addMeasurement` drops them, at baseline keeping.
   - In the farm path, `runSkippedHere` replaces `result.toolSkips` with `again.toolSkips`. `addMeasurement` therefore keeps a package whose skipped test passed locally. `SlowestTests` was already computed in `finishTierRun` from the farm attempt, so it still leaves that package out.
   - A true statement would be narrower: the cost baselines take measurements from the same kind of whole runs.

2. **LOW**: `_lym/landing/summary.md`, the F3 list "A record with no package cost has no `cpu_seconds`, which covers each of these".
   The proposed list of cases is incomplete. `checkCosts` keeps only packages that are `measured && !failed && costed`, and `measured` means a pass outside the test cache.
   So a run served wholly from the test cache, or one whose costed packages all failed, has no `cpu_seconds`, and neither case is listed.

For F1, F2 and F4 I built no further breaking case in the code.

Tool calls:
- One grep of `internal/gatecli/counters.go` for how a tool skip is detected, which my context did not show.

I created no throwaway repositories.
