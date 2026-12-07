---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed key (CallID, Tier) would also drop a guard-step run of the same tier in the same call, so the key adds GuardStep and ScopeForm. Skipping the replaced record whole would also have moved the call's start to the rerun's, so only its counts are skipped."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## What changed

- F1, F3 (`internal/gatecli/tierrun_spawn_test.go`): the test and its rows run sequentially.
  Each row lowers the soft core limit to 0 before it spawns, and a `t.Cleanup` restores the limit the process entered with.
  The doc comment gives the reason.
- F2 (`internal/gatecli/report.go`, `report_test.go`, `doc.go`): a rerun's counts replace its first attempt's in the call, while rows count both.
  `runReport` keys a run by call id, tier, guard step and scope form (`callRun`), since one call can run a tier whole and as a guard step.
  The replaced attempt still dates the call.
  The `runReport` doc, the help text and the package doc say that a rerun replaces the first attempt.
  `TestGateReport` gained a crashed first attempt, its rerun and a guard step of the same tier.
- F4 (`internal/gatecli/doc.go`): the run-records sentence opens with "Inside a hub".
- F5 (`internal/gatecli/doc.go`, `internal/gaterun/doc.go`): both package docs name the lower-hard-limit case and bound the no-dump claim to the 1-byte limit.
  The wording differs from the proposed sentence so that it passes the comment linter.
- `_lym/landing/summary.md`: brought in line with the rerun rule and the sequential test; `lym loom validate-description` passes.

Verified: `lym gate test --tier 0,1 ./internal/gatecli ./internal/gaterun` passed.
`TestVitestJUnitContract` skipped because `node` is not on PATH.

Red checks:

- `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff`, local, with `limitCoreDumps()` removed from `NewShellChild`:
  `ATiersShell` and `TheBuildsShell` failed with limits `0 unlimited`, wanting `1 unlimited`.
  One test was skipped in that run, by its nice-value guard as far as the counts show, so `ATiersShellByDefault` was not red-checked.
- `TestGateReport` with the rerun filter disabled: the two cases that hold the rerun call failed on `calls`.
- `TestGateReport` with the replaced attempt skipped whole: the same cases failed on the call's start and order.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `internal/gaterun/doc.go` twin of F5: fixed.
- fix-consistency, LOW, change description on summed counts: fixed.
- fix-consistency, LOW, change description on the spawn test: fixed.
- fix-proposal, MEDIUM, the no-dump sentence is false under a hard limit of 0: fixed.
- fix-proposal, MEDIUM, a replaced first attempt dropped the call's start: fixed.
- fix-affected-set, LOW, `internal/gaterun/doc.go` twin and the no-dump sentence: fixed, merged with the two above.

## Disputed

## Deferred

## Rulings
