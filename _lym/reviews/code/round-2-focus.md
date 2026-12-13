---
round: 2
focus:
  - "In internal/runpusher/run.go (pushUntilLevel, awaitDue, awaitMark) and the waits it reaches (pushInRound's lock.AcquireWriteLock in internal/gitrepo/pushround.go, pauserecord.Network's wait in internal/pauserecord/hold.go, the ledger lock in internal/pushledger/ledger.go): does the change identify and fix the wait a pusher stops in across a suspend while it keeps its lock, as the task's Aim asks, in addition to any takeover of a stalled holder, and do the commit's Root-Cause trailer and the change description name that cause?"
  - "In internal/runpusher/holder.go (endHolder, lockOrTakeOver): what happens, and what is logged, when the lock's holder left no holder record, such as a pusher started by a build without the record, or is registered nowhere?"
  - "In internal/runpusher/holder.go (holderStalled, lockAsHolder) and the recordAttempt call in run.go: can a second newcomer end a pusher that has just taken the lock over, before that pusher has recorded its first attempt?"
  - "In internal/runpusher/start.go (the branch for a lock that is not free): when a stalled holder cannot be ended, what stops every board write and dobby tick from spawning another pusher, and when is a takeover retried?"
  - "In internal/runpusher/holder.go (attemptDeadline, the landing target after a landed attempt) with run.go's awaitMark and awaitDue waits: can a hung landing holder be told apart from a waiting one, or does its target stay unpushed while it lives?"
  - "In internal/runpusher's tests: is the takeover of a really held lock, through the holder record and runproc.EndRecord, exercised by any test, or are Lock and EndHolder faked everywhere?"
  - "In internal/runpusher/holder.go (holderRecord, endHolder) with EndRecord in internal/runproc/end.go: can a leftover holder record whose pid was reused make the takeover end an unrelated hub process?"
---

The entries follow the open questions about the takeover's cause, safety and test coverage.
