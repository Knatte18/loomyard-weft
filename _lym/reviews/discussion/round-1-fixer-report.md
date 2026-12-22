---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The two settled lists are made as proposed, but CodeTipFromTransition moves from the going list to the kept one. Coverage shows that only TestInstallRequiredSeams reaches it among the tests measured, in a step D5 trims away, so dropping its table would leave the rule unreached."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The checkout step is kept as proposed, but ReconcileRefusesUnreachableOrigin is kept too instead of going unreplaced. Checkout stops at its own probe in targetWeftTip (internal/fabricengine/checkout.go), before resolveWeftBranch, which reconcile relies on, so the checkout step would still pass if reconcile began to fork a records branch."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer report

## What changed

All edits are in `_lym/discussion/decision-record.md`, plus a round entry in `_lym/discussion/support-log.md`.
No code or test changed.

- **F1:** D3 step 4 now stops before any merge into the parent and asserts the parent's head is unchanged.
  It says the pass without the lock may first merge the upstream tip into the task branch, and how the step handles that.
  The D3 criterion says the same.
- **F2:** D12 reads the row by `--slug`, for the before and the after figure alike, after an unfiltered whole-package run.
  The row's `measured` time must match that run's `start` in `tier_runs`, to the second.
  "Figures today" names the slug its figures come from.
  I read that slug's rows: 1,073, 1,906, 2,733 and 3,282, as in the table.
- **F3, fixed differently:** D7 has one list that keeps a table and one that goes.
  D2 says a test of these packages counts as reaching a rule only when D3 to D8 keep it.
  I measured coverage again at tier1.
  Each rule on the review's kept list had 0% from all of `internal/fabricengine`
  and from the `internal/fabriccli` tests D5 keeps, run before trimming.
  `CodeTipReadKept` and `TakeoverSlugs` are reached by tests of `internal/pairteardown` that D4 keeps as they are.
  `RefuseAddParent` is reached by the `--parent` assertion D5 keeps.
  No tests beyond those three packages' were measured, and D7 says so.
- **F4:** L1 takes the rows D3's steps 1 to 3 replace, and L2 and L3 take the rest of those tests.
  T1 takes `SuccessfulRemovalDropsThePairsLedgerEntry`, the one row of its table that checks the ledger entry is gone.
- **F5:** run mail is gone from the removal flow's assertions.
  `TestDropPairRunMail_InstalledDropper` goes with nothing in its place, with the reason.
- **F6:** `TestCancelUnderWay` is kept with its three rows and risk U, and T2 names it.
  A search for other tests with a cancel intent found none that shows the real function driven through a teardown.
- **F7, fixed differently:** `TestCommand_PushAndSyncFlow` takes both the checkout and the reconcile refusal.
  The rationale and the D5 criterion say so.
  Neither step was run on the push flow's hub, nor checked to fail with its code broken, since this round changes no tests.
- **F8:** the acceptance criterion accepts a test named with the D2 bullet it stays under.
  D2 says only its bullets extend the kept lists.
- **F9:** D11 allows the lowered entry in `cmd/lym/filelength_test.go`, and D10 names it as L5's edit.
- **F10:** L3 names `queueUpkeepOrder`, and T2 names `pairRemover`, each with its test.
- **F11:** D9 says where `SeedDropped` is set and read, and that `Dropped` still takes the seed commits.
  The C1 row now says "the two fields D9 names".
- **Also changed:** the open risk on how the verdicts were reached now says D7's unreached rules rest on coverage.

## Self-check

All four forks returned a report.

- fix-proposal, MEDIUM: the checkout step does not hold reconcile's refusal. Fixed: both steps are kept.
- fix-claims, MEDIUM: the shared-function reason for dropping the reconcile step is false. Fixed with the finding above.
- fix-claims, LOW: the D5 rationale overstates what the push flow holds. Fixed with the finding above.
- fix-claims, LOW: the `TestCancelUnderWay` reason holds only for a run dobby drives between passes. Fixed.
- fix-consistency, LOW: `ReadOriginForVerdict` has no stated fate.
  Fixed: it goes, since the kept tests reach it, at 75% in each run measured.
- fix-consistency, LOW: the run-mail test has no part. Fixed: T2 names it.
- fix-way-forward, LOW: D12's command names no package. Fixed: it names the package path.

## Disputed

## Deferred, with reason

## Handed to the parent

## Rulings
