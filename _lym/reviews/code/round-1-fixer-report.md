---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1, commit `9137fb4ff`: the "died driver proceeds to the success envelope and logs why" subtest of `TestSmokeBootstrapLifecycle` (`internal/loomcli/smoke_test.go`) now reads the status file after the driver-log check.
  It fails unless the file is found with `State == "poisoned"`, so a read gate that persisted over the record fails the test.
  Red-check: I made `stepLocked`'s invalid-state branch in `internal/shedengine/run.go` rewrite the state to `failed` before it returned.
  `lym gate test --tier 2 ./internal/loomcli -- -run TestSmokeBootstrapLifecycle` ran the subtest and it failed with `State:failed ... want it left in the poisoned state`.
  I restored the break, `git diff` then showed only the intended test lines, and the same run passed 7 of 7.
  The watchdog writing the status file in that window stayed unverified beyond those two runs, which behaved consistently with no such write.
- F2, `_lym/landing/summary.md` lines 12-18: the `TestRunFarmAttempt` bullet now says it drops rows other farm tests cover and corners nothing critical rests on.
  The drain bullet says no other test drives a drain refusal after the lease is granted, since a refusal there only falls back to a local run.
  The `go test` bullet says the passing row's transfer and wall-time figures go untested, since a wrong timing figure lands no code.
  `lym loom validate-description` reports ok.
  The record lives under `_lym`, so no repository commit carries it.
  Commit `c512a4160`'s message repeats the old claim, and history is not rewritten.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
