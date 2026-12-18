---
round: 1
focus:
  - "internal/boardengine/ownerset.go pushOwnerAttempt: attempts past the second push through syncBoard (bolt.Push) instead of bolt.PushRecorded. Settle whether the two paths agree on what the rest of the write relies on: the error types ownerPushError classifies (unreachable origin, ErrClaimPushRefused), failed-push records and notices, mutation recording, replay-loss recording, the push-ledger settlement, and the skip flags."
  - "internal/boardengine/ownerset.go and sync.go: trace the locks syncBoard takes (push lock, board write lock) against every caller of pushOwnerCommit. Settle whether any caller already holds one of them, what commitDirty now commits under a 'board sync' message from inside a verb's write, and whether a held lock can surface as something other than ErrPushLockBusy."
  - "Bound of the wait: ownerPushAttempts together with the per-lock wait inside syncBoard and the bolt.Sync loop. Settle the worst-case time a board write now blocks, and how it composes with callers that already retry ErrPushDeferred (internal/loomcli/aheadwiring.go writeThroughDeferredPush, the dobby's board sync and restart for PassExitBoardPushDeferred) and with any timeout or cancel around them."
  - "Against the record's Goal: settle whether each reported path (the start's catch-up, the dobby's whole catch-up from origin, the write that held the lock once it releases it) now reaches a push of the pending commit, including when the commit was already pending before the write ran and when the write itself changes nothing."
  - "Prose that describes the old single-retry behaviour: check comments the diff did not touch or only partly touched, for example the ownerPushRetryWait comment, internal/boardengine/registrysetter.go, internal/dobbyengine/geometry.go and starts.go, internal/shedtransient, and doc.go files, against the new behaviour."
  - "Tests: settle which of the new behaviours a test reaches (the board-sync attempt, a sync whose locks stay held, refusal after the last attempt, a push error returned by the sync path), whether the loosened TestBoardWrite_PullAndPushOutcomes case still checks the refusal, and whether the commit messages' Loosened-Check lines name the right tests."
---

Seed for round 1. The diff is two commits over five files in internal/boardengine; the answer key is a decision record that holds only a Goal, so scope is judged against that text.
The second commit is empty of code and corrects the test name in the first commit's Loosened-Check line.
