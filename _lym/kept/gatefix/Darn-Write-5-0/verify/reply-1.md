# Reply to report 1

## Fixed

None. No commit was made and the worktree is clean.

## Left

`farmserve.TestSocketWithAFarm/AnApprovalThatRaisesTheSumGrowsThePoolAndGrantsTheLeaseThatWaited`
(`lymnet/farmserve/listenersocket_integration_linux_test.go`) fails for two stacked causes.

1. The test never makes the server reread the policy.
   The pool resizes only at an admission or a Hello (`admit` in `peers.go`, `serve` in `dial.go`).
   The test only rewrites the policy file, so the pool stays 1.
   I tried a further `askLease` after the write, which is an admission.
   The pool then reached 2 and the holders reached 2, but `outcomeOf(queued)` never returned.

2. A queued request keeps the `peerShare` it queued with (`queueLease` in `connection.go`; `lease.share` in `scheduler.go`).
   `resize` re-clips its slot count against the pool but not against the raised cap.
   `withinCapLocked` therefore still holds it at the old cap of 1.
   The further request, queued under the new cap of 2, is the one that gets granted.
   `resize` and `answerLease` handle a cap that was lowered while a request waited.
   Nothing handles a cap that was raised.

Clearing it needs one of two choices, and the decision record makes neither:

- Product change: refresh the shares of a peer's queued requests when `admit` sees a changed cap.
  Then the lease that waited is granted, as the test name says.
- Test change: assert that a request made after the approval is granted while the earlier one keeps waiting.
  That changes the test's intended assertion, so I left it.

The report lists only this failure. I did not run the wider `lym gate test --gate darn-write` after reverting my edit.
