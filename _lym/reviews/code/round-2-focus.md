---
round: 2
focus:
  - "internal/landingshed/finalize_mergedbeam.go (beamOnUpstream, landMergedBeam): can Finalize record a landing and answer Done while the local parent lacks the beam's work? Settle it for a recorded pull request merged into another base than the parent branch, a fetch that does not show the merge, skipped pushes, a parent with no upstream, a parent that changed the same lines after the merge, and a merge commit the repository lacks. Check that internal/beamcli/land.go mergedWithEveryCommit agrees on what counts as merged, and that the tests in internal/landingshed/finalize_pr_test.go and internal/beamcli/land_test.go check it."
  - "A beam whose code branch GitHub deleted after the merge: does it finalize on its own through both owner checks (syncForMergedBeam and landHeld in internal/landingshed) and through the steps after Done, the records push and the pair teardown (internal/pairteardown/runread.go)? Do every other stop verdict and the parent-owner check still hold, and does any exception stay confined to the one landing call?"
  - "internal/beamcli/dobbybeamland.go (beamLandReading, hubLandSeams): how often is GitHub read while a beam's landing keeps being refused, against what internal/beamcli/doc.go states, and can a held-back refusal hide a changed cause or keep a fixed landing from starting?"
---
