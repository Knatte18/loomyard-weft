---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/newdeps_conditions_integration_test.go:85
    summary: No step after AnAuthRefusalStopsAPair wants an empty reason, so a code-branch clear that did nothing would go unnoticed and would let RefusedPushOfTheRecordsBranchStops pass on the leftover Auth record even when the records-branch refusal does not stand
    fix: "In `TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush`'s `steps` table, move the `AnAuthRefusalStopsAPair` row (lines 85-86) up to sit right after `NothingStandingHolds` and before `HandOverMarkOfTheRunStops`. `Conditions` reads the refusal before the hand-over mark (`internal/runpusher/run.go:178-190`), so an Auth record its reset left behind turns the hand-over step's result into the refusal reason and fails it. A mark left after the hand-over step is still caught by `ANotFastForwardRefusalHoldsNoPair`, which wants an empty reason. The doc comment needs no change. Unverified: that the flow fails once `ClearPushFailure` is made a no-op; this needs a local run."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:12
    summary: The Measure table's Top-level tests row says 22 before and after, but the package declares 24 top-level test functions besides TestMain, and docs/benchmarks/test-package-cost-ranking.md:72 records 24
    fix: "In `_lym/landing/summary.md`, change the `Top-level tests` row to `| Top-level tests | 24 | 24 |`. That is the count of `func Test…` functions other than `TestMain` across `internal/runpusher/*_test.go`, and it matches the ranking doc's row. If the 22 came from a lym verb, name that verb instead."
---

### [LOW] The code-branch reset after the Auth step is never checked

**Location:** `internal/runpusher/newdeps_conditions_integration_test.go:85`

**Issue:** Each step's reset clears the code branch's failed-push record (line 111).
The hand-over-mark reset is checked by the next step, which wants an empty reason.
The clear after `AnAuthRefusalStopsAPair` is not: the only later step is `RefusedPushOfTheRecordsBranchStops`, and it wants the same refusal reason.
`PairRefusalStands` matches a standing record of either the records branch or the code branch, so a leftover Auth record makes that last step pass whether or not its own records-branch refusal stands.
Before the diff, that step ran on a fresh hub, so only its own record could produce the reason.
`ClearPushFailure` works today: it builds the same key as `RecordPushFailure` from the same `gitkit.CurrentBranch` read.
So the gap is a regression the test would no longer catch, not a wrong result now.

### [LOW] The change description's top-level test count is wrong

**Location:** `_lym/landing/summary.md:12`

**Issue:** The board entry's Measure section asks for the top-level tests before and after.
The table states 22 and 22.
The package's `_test.go` files declare 24 `Test` functions besides `TestMain`, and the diff adds or removes none.
`docs/benchmarks/test-package-cost-ranking.md:72` records 24 too.
The processes and git calls are right: 410 and 406 are the tier2 baseline in `lym gate report` package_costs, and 187 and 183 are the latest tier2 run on septim.

## Focus verdicts

- Resets against what each block writes: the failed-push clear uses the key `RecordPushFailure` writes, and `DropHandOverMark` removes the mark `WriteHandOverMark` wrote.
  The board rewrite leaves a non-beam `task1` entry where the fresh hub had none.
  `Conditions` never reads the board, and `beamPair` gives false both with no entry and with a non-beam one, so the difference has no effect.
  The records-branch step's hook and record stay, and nothing runs after it.
- Can each step still fail for its rule: the hand-over step and the Auth step can.
  The records-branch step can be masked by the unchecked reset (F1).
  The rescued-class steps that want an empty reason would pass even if their block recorded nothing; the old per-subtest form had the same weakness, so the diff adds none there.
- Kept checks: all eight rows remain as steps, with the same names and wants.
  The `PauseHolds` checks depend only on the target's `Pair` and `Kind` (`run.go:204-212`), so running them once before the steps checks the same thing.
  The doc comment's ordering and stop-on-failure claims match the code: `t.Run`'s result ends the loop, and the resets still run after a failed `t.Errorf` check.
- Other per-test builds in the package: none are left to fold.
  `pairTargetIn` makes a temp directory and a gitdir file and runs no git, and `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess` needs its own holder process per case, as the summary says.
- Measure figures: processes and git calls match the gate report.
  The test count does not (F2).
  The commit message says this test started nearly every git call in the package.
  That holds: the other tests build no git fixture, and the drop, from 406 to 183, comes from this file alone.

## Rejected

- No fork finding was rejected. The two fork reports of the wrong test count describe the same defect and were merged into F2.
