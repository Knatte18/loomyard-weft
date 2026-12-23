---
round: 2
focus:
  - "In internal/runpusher/parent.go (settleParent, SettleRefused, payOwedSteps), follow a context that ends during a hand-over or any other owed step: does any path still write a failed-push record or notice, and does the hand-over stay owed for the next pass?"
  - "In internal/runpusher/inprocess.go (hostedHolderReleaseWait, endHostedHolder), list the steps on a pusher's path that a cancel does not end, including the host wait's nap (hostwait.ProbeInterval), the teardown-lock and push-lock waits of a pair's push and the retry loop of pushOwnerCommit: is the release wait, with its comment, the text of internal/runpusher/doc.go and _lym/landing/summary.md, consistent with them?"
  - "In pattern/PATTERN-pair-remote.md, internal/runpusher/doc.go and _lym/landing/summary.md, check each claim about which waits and calls end with the context against the lock calls a pusher makes, including pushledger.Update, the helpers in internal/state/state.go and the Bolt's write lock in internal/fabricengine/bolt.go."
  - "In internal/runpusher/inprocess.go (endHostedHolder) and internal/runpusher/holder.go, consider two takeovers of one lock that overlap: can one cancel, or report as not ended, a holder other than the one it judged stalled?"
  - "In internal/lock/lock_test.go, the subtest `a cancelled wait returns and never keeps the lock`: does it fail when a cancel that arrives during the wait is ignored?"
---

The entries follow the areas where round 1 found open questions: cancellation coverage on the pusher's path, the takeover inside the host, and whether the test and texts match what the code does.
