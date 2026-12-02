```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F2, F3, F4, F5, F6, F7, F8, F9, F11, F12, F13). I built a concrete failing case for each, and none held.

No findings.

- **F3** (`ExitCode != 0`): this also merges a re-run whose failing package is not the slow one, but that is a real re-run failure and the slow package is still judged from `packageTimes`. A stray line is not added twice, because the `runTierChecked` stray cause already sits in `again.causes`.
- **F4** (stray line in the void path): `again.log` was already appended before the void check. The stray line reaches `causes` once and the exit goes to 1. `checkBudget` then reads the result as mixed, since `ExitCode` is no longer 0.
- **F5** (`FailedTests`):
  - A block holding only budget lines before a block naming `TestA` returns `[TestA]` with true, which is the intended D4 path.
  - A block with an empty body, or a cause line, still refuses.
  - `reportFailureLine` readers (`TierRunFailures`, `TierFailureNames`, `ReportedFailures`) are unaffected. The finding line ends without a colon, and a finding-only block under a tier reads as "names no failure", which is correct.
- **F8** (pending test times): the pending map resets on `start` and folds only on an uncached closing pass. It drops on a cached or failed close, so a multi-command package sums correctly.
- **F9** (own directory for a `.go` file): the root-level file maps to root, and a cut path still climbs. A deleted package directory matches no measured package.
- **F6, F7, F11, F12, F13, F2:** no breakage. The `BudgetWayForward` rename has no outside reader, and `linesWith` is still used by the record assertion.

Tool calls:
1. Read `internal/gateslot/runlog.go` lines 740–889. My context lacked the other failure-report readers, which I needed to check against the new finding-line handling.

I created no throwaway repositories.
