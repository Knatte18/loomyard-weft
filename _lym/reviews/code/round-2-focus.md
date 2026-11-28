---
round: 2
focus:
  - "Tests of internal/fabricengine, internal/fabriccore and internal/fabriccli over the review range: does fabric's test code shrink as the decision record's added entry and acceptance criteria ask (`git diff --numstat`), and does each deleted or merged assertion keep a holder, on the same behaviour and no looser, or a Loosened-Check trailer with a measured cause?"
  - "Engine reads and wiring behind the fabriccore rules (judgeBranch in internal/fabricengine/originreconcile.go, move in originreconcilemoves.go, reconcileEnded in originreconcileended.go, readLocalBranch in pusherreads.go): would a test fail if the rewritten-branch read, the move-record read, the teardown error or the ahead and held ancestry reads broke, or does every remaining holder set the fact by hand?"
  - "Rows in internal/fabriccore/failedpush_test.go and pushside_test.go: does each branch of BranchStopWayForward, the unreachable-origin retry and single-attempt rules, the unseeded-board refusals and the Bolt side's namespace error have a row that fails when that behaviour breaks?"
  - "internal/boardengine/originreconcile_integration_test.go and pushreplay_integration_test.go: does any seam or lookup stand in for a repository module (teardown, parent lookup) against PATTERN-test-stand-ins, and is any helper declared twice or copied from internal/fabricengine against PATTERN-test-isolation?"
  - "internal/fabriccore/pushside.go and internal/fabricengine/pushclassified.go: does the core repeat as a literal a name the engine holds as a constant (the discard-work flag, the origin tracking-ref prefix), does every snapshot field have a reader, and do the way forwards, errors and log lines still say what the review base said where the answer key asks no change?"
---

The entries cover the moved and deleted tests and the push core, where round 1's findings cluster.
