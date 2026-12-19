---
round: 2
focus:
  - "In internal/machinecli/sweep_integration_test.go, check newSweepFixture and the steps that share it: when the RenameSweepsEveryHub step runs the rename to osl46, which beams are held only by origin and not yet by hub a's local board, given that the earlier refused collision step runs checkHub, which pulls hub a's board (internal/machinecli/set.go)? Settle whether the step's assertions still check that a rename takes in and sweeps an origin-only beam."
  - "Check _lym/landing/summary.md's account of what the refused collision leaves behind against what the test and checkHub's pull do."
---

Both entries cover the shared fixture of the folded sweep test and its description.
