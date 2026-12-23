---
round: 2
focus:
  - "In internal/landingshed/finalize.go, follow a fixer turn that ends with the gate failing over a parent that has moved (`fixerEndParentMoved` in `runFixer`, then `judgeFixerChange` and `rebaseAfterParentMerge`): are all lines a fixer wrote, over every turn and across parent merges, still measured against the fix caps (`FinalizeFixMaxLines`) without counting the parent's commits?"
  - "On the same moved-parent path in internal/landingshed/finalize.go, can a fix review or a new fixer session start on a tree that does not hold the current parent, against the decision that the fixer starts only when the gate still fails on a tree that holds the current parent?"
  - "In internal/landingshed/finalize_stand.go (`standBehindQueue`, `waitBehindQueue`, `standState.stood`), check the wait behind queued runs for a pull-request landing that has no queue entry and for a pause that covers the run: can two runs wait for each other, can a resumed run land ahead of the runs it stood behind, and is any queue entry or wait left that nothing ends, a cancelled run included?"
  - "Where a record or a wait gained new meaning (the `failed` outcome in internal/landingqueue/queue.go, the `lock_queue` kind in internal/landingwait/record.go, any field added to the fixer-attempts record in internal/landingshed/fixerattempts.go), do every definition, docstring and reader agree with what is now written?"
  - "Check each claim in _lym/landing/summary.md against the code as it now stands: the halt after a fixer's own turn, the door named under Merge danger, and the tests named as run or not run."
---
