---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code round 2

## Changes

F1, commit `05f5ff62a`:

- `measurement` has a `farmUnconfirmed` field. `budgetRerun` sets it when the rerunner's cause opens with the new constant `farmUnconfirmedCause`, which `rerunOnFarm` puts first.
- `judgeBudget` appends a notice of the new kind `gateslot.BudgetNoticeRerunVoid`, with the void text in `BudgetNotice.RerunVoid`, and no finding. `noticeLine` renders it.
- `rerunOnLocalSlots` also returns a cause when the local attempt itself comes back with a refusal, since that re-run ran on neither machine.
- Docs: `internal/gatecli/doc.go`, `docs/gate-farm.md`, `internal/gateslot/budgetrecord.go` and the change description.
- The fact the `fix` key left unverified: the fixture rig can fail both the local acquire, through the pool's `Limits` function, and the local build, through a command that fails only in the prime.

Self-check fixes to F1, commit `33b020410`:

- A shared build that fails for the local re-run fails the run with the build's exit code, still with no finding. `e.failed` alone only feeds the failure report, so the call would have exited 0.
- A run holding a `rerun-void` notice is not recorded green, so a later call measures the package again.
- A farm follow-up run that ends with no verdict, on a call not cancelled, is re-run on this machine like one the farm could not start.

Tests, in `internal/gatecli/farmroute_integration_linux_test.go`: new `fallbackCases` rows for no local slots, a refused local attempt, a failing local build and a farm follow-up with no verdict. The over-budget rows also check whether a green record was written, on a clean repository of their own, and the rows' tier now declares `all_targets` so a pass records.

`lym gate test --tier 0 --tier 1 ./internal/gatecli ./internal/gateslot` passed after the last change.

Red checks, each a run of `TestFarmFlowsOnOneLiveFarm/FallsBackAndRerunsLocally` on tier1 that showed the rows failing, with the breaks restored and the tree clean afterwards:

- Without the refusal branch of `rerunOnLocalSlots`: the refused-local-attempt row failed with a budget finding.
- With `judgeBudget`'s unconfirmed branch disabled: the no-local-slots and refused-local-attempt rows failed with a budget finding.
- With the failed build leaving the run passed: the failing-local-build row failed with `runGreenAware() code = 0`.
- Without the `budgetUnconfirmed` condition in `runGreenAware`: the no-local-slots, refused-local-attempt and failing-local-build rows failed with `green record written = true`.
- With the no-verdict fallback disabled: the no-verdict row failed.

## Self-check

- fix-consistency: no findings.
- fix-code-correctness 1, BLOCKING, a failed local build let the call exit 0: fixed.
- fix-code-correctness 2, LOW, the unconfirmed pass was carried: fixed.
- fix-proposal 1, MEDIUM, the unconfirmed pass was carried: fixed, merged with fix-code-correctness 2.
- fix-affected-set 1, MEDIUM, a farm follow-up that judged nothing without a fallback still filed a finding: fixed differently. The no-verdict results, which include the farm's own refusal and low free space, now re-run locally. The two `refusal` returns of `runFarmAttempt` (a lacking package and a counter that does not build) are unchanged: the attempt under the same lease has already passed the same counter and dependency steps. I did not drive either on a follow-up run, and if one occurred it would still file a finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.

## For the parent

The review's first "Seen but not raised" item weighs more after F1. A build refusal in the local budget re-run leaves `buildDone` set with no `buildFailure`, so a later shared-build tier runs without the build. Before F1 the budget finding failed such a call; now that tier's own result decides it. I left it unchanged, since the review put it to the parent. Clearing `buildDone` on that refusal in `rerunOnLocalSlots` would close it.
