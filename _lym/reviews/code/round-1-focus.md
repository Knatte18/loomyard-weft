---
round: 1
focus:
  - "`leadsBatch` in `internal/landingshed/finalize_batch.go`: it accepts `queueAlone` for a run with a fixer change and a passed pre-verify, then returns true. Settle whether `queueAlone` includes runs with outcome `failed` or `conflict` that the Sketch says land alone, and whether the old `action == queueLead` guard is still honoured for the no-fixer-change path."
  - "`leadsBatch` clears the queue outcome with `SetOutcome` before the batch is known to form. Settle what happens when `leadBatch` ends with a batch of one, a refusal or an error: is the run left with no outcome and open to another leader, and does the 'no outcome gets failed before its own fixer' invariant in `doc.go` still hold?"
  - "`preVerifiedAtTaskHead` compares the task head to `fz.preVerified.taskHead`. Settle whether this proves a gate pass judged the fixer change, as the Sketch's 'judged at the task head, its outcome cleared' requires, including when `fz.preVerified` is stale, from an earlier pass, or set with a failing result."
  - "`bisectBatch` and `chainBisection.leaderFirst` in `finalize_batch.go`: `bisectBatch` calls `holdsFixerChange` again after the outcome was cleared. Settle whether it still reports the fixer change at that point, and whether the leader-first path is correct for chains of length 1 or 2 and when the leader's prefix passes."
  - "The Goal asks to find why a waiter queued before the holder got the lock after it, and why a holder's batch skipped a run already queued. Settle whether the diff's only fix, a fixer-change leader, covers that incident, and whether the diff leaves the queue-order part of the Goal unaddressed without a Sketch entry that narrows it."
  - "`internal/loomcli/finalize_queue_integration_test.go`, the new subtest: settle whether it fails on the code at the review base, and whether its assertions (two gate runs, ledger landing, waiter landed) pin the leads-a-batch behaviour. Check `TestChainBisection_FindsFirstFailingCommit` rows against test economy and the bisection's independent expected values."
  - "`pattern/PATTERN-landing.md` against the declared `PATTERN-landing` change: settle whether the Leader, Batch, Bisection and Alone bullets carry the declared text, and whether `doc.go` and the pattern agree on which runs lead and which land alone."
  - "`cmd/lym/filelength_test.go`: the ratchet for `finalize.go` drops to the new length. Settle that the number equals the file's real line count and that the repository's file-length rule is met by `finalize_batch.go`."
---

Seed focus drawn from the committed diff over `843bbefc0..HEAD` and the decision record's single added decision.
The record's Goal reads as an incident report; the diff addresses its fixer-change half, so scope against the Goal is the first question.
