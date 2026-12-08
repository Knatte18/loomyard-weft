---
round: 2
focus:
  - "In internal/landingshed/finalize.go (gateAndFix, landUnderLock, mergeAndGate) and internal/landingshed/finalize_join.go (leadQueued), with takeBatch, BuildChain and landPrefix in internal/landingshed/finalize_batch.go: a lone leader's queue entry TaskHead is written by joinQueue (internal/landingshed/finalize_queue.go) before the lock. Check whether a leader whose locked merge-in made a new merge commit (fz.mergedUpToDate false), and whose watched lone gate a joiner then stops, ends up in the rebuilt batch, so that one chain gate lands both runs. Check whether BuildChain merges a task head that already holds the chain's base cleanly."
  - "In internal/loomcli/finalize_queue_batch_test.go TestFinalizeQueue_LandsABatch: is there a phase where a run joins while a chain gate of two or more runs is young, so that a break of the fz.join.joined check in leadBatch (internal/landingshed/finalize_batch.go) would fail a test? Without that check, gateChainCommit's zero result after a cancel has an empty reason, judgeBatchGate reads that as a pass, and the chain lands ungated."
---

Both entries cover the gating areas of round 1: the leader's stale entry head after a locked merge-in, and the missing test for the joined check that guards against landing an unjudged chain.
