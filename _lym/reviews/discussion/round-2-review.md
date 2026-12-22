---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

No kept finding.
This round is incremental, so a new finding is raised only at BLOCKING, and none reached that.

## Prior findings, as checked

- **F1:** D3 step 4 now stops before any merge into the parent and asserts the parent's head.
  It names the lock-free merge of a diverged parent's upstream tip, and isolates or resets the task branch.
  `mergeUnlocked` and `syncParent` in `internal/landingshed/finalize.go` run in that order.
- **F2:** D12 names the slug, the whole-package run without `-run`, and the match of `measured` with the run's `start`.
  `runReport` in `internal/gatecli/report.go` prints both from the same recorded start.
- **F3:** D7 has two settled lists.
  Tier1 coverage run in this round gives 0% for each kept rule but `CodeTipFromTransition`,
  from the `internal/fabricengine` tests, the `internal/fabriccli` tests D5 keeps
  and the `internal/pairteardown` tests over real git that D4 keeps.
  `TestInstallRequiredSeams` alone reaches `CodeTipFromTransition`, which supports the fixer's departure.
  The kept `internal/pairteardown` tests reach `CodeTipReadKept` and `TakeoverSlugs`, as D7 says.
  All these runs took the tests untrimmed.
- **F4:** D11 gives L1 the rows steps 1 to 3 replace, and T1 the ledger row.
- **F5:** the run-mail assertion is gone, and the run-mail test goes with nothing in its place, with the reason.
- **F6:** `TestCancelUnderWay` is kept with three rows and named in T2.
- **F7:** the push flow takes the checkout and the reconcile refusal.
  Checkout stops in `targetWeftTip`, and reconcile reaches `resolveWeftBranch`, so keeping both is right.
- **F8:** acceptance criterion 2 accepts a test under a D2 bullet, and D2 says only its bullets extend the kept lists.
- **F9:** D10 and D11 assign the lowered `cmd/lym/filelength_test.go` entry to L5.
- **F10:** L3 names `queueUpkeepOrder`, and T2 names `pairRemover`.
- **F11:** D9 says where `SeedDropped` is set and read.

## Rejected

- T1 leaves the row `CancelledRecordIsDeletedAfterTheRemovalAndGivesNoWarning` to T2 though its flow replaces it
  (`lens:interactions`): not replaced.
  D4's flow step writes the records under slugs of their own, which is what `TestRemovalSeams` does,
  and T1 takes the narrow tests its flows replace.
  The table row drives a whole removal, and D4 drops it with the other order and warning rows.
- D7 drops the tables of `TeardownNotice`, `TeardownWayForwards` and `PendingTeardownOf`, which no measured test reaches
  (`lens:interactions`, `lens:walkthrough`, `lens:bound-breaker`): the facts hold, but this is not BLOCKING.
  A lost text there is none of W, G, P or U, and D7 has wording asserted only for a discarding or forcing way forward.
  The writer of C3 can keep both assertions in the kept `FailedTeardownSteps` table, where they stand today.
- D12 bars any rise in git calls though the count may vary by a few calls (`lens:bound-breaker`): not BLOCKING.
  The two figures compared are of different tiers, and no run of one tree twice was shown to differ.
- The criterion on the dead-code guard can be read as its allow list (`lens:interactions`): a NIT.
  The guard's report is the plain reading.
