---
round: 3
focus:
  - "internal/landingshed/finalize_batch.go gateChainCommit and bisectBatch: does a test now drive the bisection with a non-empty probe, so a prefix whose probe fails runs no whole gate call and a prefix whose probe passes runs the whole gate before it lands? If the batch gate's verify gained a seam, check that production wiring still reaches verifytree.Verify when the seam is unset."
  - "Any new seam or test added for the batch gate's verify: does it follow the repository's test-stand-in and test-only-code entries, and does it avoid a per-case test that one broad test could hold?"
---

Round 2 left one open finding, the missing flow test of the probe branch in `gateChainCommit`.
