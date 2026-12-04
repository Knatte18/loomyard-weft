---
round: 1
focus:
  - "Compare hubpull_integration_test.go against its base: does CopyHub plus AddPair give the task pair the same state (branches, worktrees, upstreams, remote pushes) the template pair had, so every pull step's assertion still checks what it did?"
  - "In worktreeseam_integration_test.go and reconcile_missingbolt_integration_test.go, does a CopyHub hub match a NewHub hub in everything the test reads or mutates (origin bares, PrimeRecords, PrimeWorktree branches, upstream state), and is each copy independent of the template and of the other copies, since the tests push, commit on bares and install a seam?"
  - "Check the diff against the amended record: the three tests keep every assertion, TestCommand_CloneAndReconcileOverAClonedHub keeps its own bares, and no change lands without the measurement the record requires. Does the change description report the before and after numbers with load averages for both measurement pairs, and do its claims of gain carry a sign that the measured run reached the changed tests?"
  - "Does the commit message's claim that the binary builds no one-pair template hold, i.e. no other caller in internal/fabriccli still passes Pairs with the template slug, and does the stale 'built before the seam is installed' comment still read true after the change?"
---

Small test-only diff in `internal/fabriccli`; the weight is on behavioural equivalence of the copied hubs and on the measurement claims.
