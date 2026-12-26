---
round: 2
focus:
  - "In `gateChainCommit` (internal/landingshed/finalize_batch.go) and `Verify` (internal/verifytree/verify.go, the loop around lines 464-503): when a hub pause stops the batch gate command after it rewrote a tracked file, what result reaches `judgeBatchGate` and `bisectBatch`, and can a queued run be marked failed for the gate's own changes? Check also that any repeat of the verify call ends for every result, including a tree dirty only with untracked files and a failing discard."
  - "Does every place that lists each `landingshed.DetachDeps` field include `Discard`, among them the fixture in internal/testkit/envkit/envkit.go and the `intentionallyNil` table in internal/battencli/rig_test.go, and do `TestFullEnv_FillsEverySeam` and `TestWire_EverySeamFilled` hold on the current tree?"
---

The review starts from the committed diff. The two questions cover the pause path through the batch gate and the listings of the new seam.
