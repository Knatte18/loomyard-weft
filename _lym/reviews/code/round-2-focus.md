---
round: 2
focus:
  - "internal/landingshed: the pre-verify (finalize_preverify.go, preVerify) gates while the run's queue entry has no outcome, so a lock holder's takeBatch (finalize_batch.go) may take and land the run meanwhile. Settle what each pre-verify path does then, a passing gate, a failing gate and a fixer turn, through runFixer in finalize.go, keepOutOfBatches in finalize_queue.go, actOnOutcome and landHeld: can fixer commits be dropped, an attempt be charged, or a landed run be gated or recorded wrongly?"
  - "internal/landingshed: checkGate and preVerifiedStands decide whether a passed pre-verify still stands under the lock. Settle whether a task head moved after the pass, with the parent unmoved, is gated again under the lock, and whether a test in finalize_preverify_test.go would fail if the task-head comparison were removed."
  - "internal/landingshed/finalize.go, Call: settle how gatherBatch, the batch-leading condition and a standing pre-verify interact on a first pass, including a parent that moves after the pre-verify passed."
  - "Settle whether the Finalize paragraph of docs/overview.md, the package doc in internal/landingshed/doc.go and the SlotsFlag doc comment in internal/farmwire/pairing.go agree with what the code does. For SlotsFlag, check restartAs in internal/farmserve/restart_linux.go, which re-execs an updated binary with the server's own arguments."
---
