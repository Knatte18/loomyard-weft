---
round: 1
focus:
  - "Cancellation coverage, the Goal's first check: walk every path under runpusher.Run for each target kind (board, prime, pair, landing, beam) and settle whether each blocking call ends with the pusher's context. Cover remote git calls, lock waits, sleeps, backoffs, host and pause gate waits, and the parent seams. Include callees the diff did not touch that still use a context-free handle or lock. Check what internal/runpusher/doc.go and pattern/PATTERN-pair-remote.md claim against the result."
  - "Context plumbing: at each call site that now passes a context (NewDeps, loomcli/pusher.go, prepush.go, landingdeps.go, beamcli/dobbydeps.go, fabricengine), settle whether it is the hosted pusher's own cancellable context or one that the takeover's cancel never reaches."
  - "After a cancel: follow the error through fabricengine, boardengine and runpusher. Settle whether a cut-short push stays owed with no failed-push record, notice or ledger reason, including errors from a killed git that do not wrap context.Canceled, a context that ends between two steps of a multi-step write, and callers that treat a failed call as an answer from origin."
  - "Takeover mechanics in runpusher/inprocess.go and holder.go: the lifetime of the hostedHolders entry across release and re-take, whether the cancel loaded belongs to the holder the record names, the gap between taking the lock and storing the cancel, two takeovers racing, and the probe lock followed by lockOrTakeOver's own acquire."
  - "oslock.AcquireWriteContext leaves a goroutine blocked in flock after a cancel. Settle what that late acquisition does to the next holder, to try-lock and bounded-wait callers of the same path, and to the lock's holder record."
  - "gitrepo/pushround.go on a cancelled round holder: what happens to its own and to other processes' queued requests, including ones already sent in the batch or in an earlier URL group, and who runs the round for those left queued."
  - "gitexec: the cancel of a running remote command (the kill, the wait on its pipes, the stall retry, the spawn-again retry, the kill reporter) and whether hostedHolderReleaseWait and its comment match the longest steps a cancel does not end."
  - "Tests: after the commit that folds cases into existing tests and removes a lock test row, settle whether every removed or merged assertion is still made and whether each new case fails without the change it names."
---
Seed focus only, taken from the Goal and the committed diff; nothing here is a judged finding.
