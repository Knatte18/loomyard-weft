# Fold runpusher's start-condition cases into one flow over one hub

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/runpusher` among the costliest Go test packages by the processes and git calls its tests start.
Nearly all of them came from `TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush`, which copied a hub and added a pair for each of its eight cases.
Those cases now run as ordered steps over one hub and one pair, and every case the old subtests checked is still a step.
Only that test file changes; no production code does.

| `internal/runpusher` | Before | After |
|---|---|---|
| Processes | 410 | 187 |
| Git calls | 406 | 183 |
| Top-level tests | 22 | 22 |

Before is the package's recorded baseline for the slowest test level on the build farm.
After is one run of that level on the farm at this branch's tip.
The top-level and subtest counts stay as they were.

## Design decisions

- After its check, each step clears the code branch's failed-push record and the hand-over mark, and rewrites the board entry without the beam flag.
  The next step then starts from a pair nothing stops.
  A refusal is checked before the hand-over mark, so leaving either in place would hide or fake the next step's result.
- The records-branch refusal step runs last.
  Its refusing pre-receive hook and its failed-push record stay in place, and no later step has to undo them.
- A failed step ends the flow, since the later steps rely on the state it leaves.
- The pair and prime `PauseHolds` checks ran in every subtest.
  They now run once, before the steps.
- Nothing else in the package is worth folding.
  The other tests start no git calls.
  `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess` starts one holder process per case, and each case needs a holder of its own.

## Merge danger

**Door:** two-way
**Blast radius:** tests
