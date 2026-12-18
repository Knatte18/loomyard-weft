---
round: 2
focus:
  - "In `git diff e11482f81da551f5eca3e69fbc8cdc8ada208ec4..HEAD`, check the tests of the `removeDenied` seam that `Root.SweepRemovingDenied` takes (`internal/lymtemp/sweep.go`), which production fills from `internal/cleanupcli` through `sweepUserTemp` (`internal/cleanupcli/segments.go`). Does any test hand-write a stand-in that PATTERN-test-stand-ins forbids, does a test drive the sweep with the real remover, and would that test fail if the permission-denied branch in `sweep.go` were gone?"
  - "Check the tests in `internal/cleanupcli/subordinatetree_linux_test.go` that build subordinate-id-owned trees: does every failure or skip path remove what the setup created, and can any of them touch the shared temp root?"
  - "Check the `## Merge danger` section of `_lym/landing/summary.md` against what `lym cleanup --apply` deletes after the diff."
  - "Check what a permission-denied removal reports on a platform with no subordinate-tree remover (`internal/cleanupcli/subordinatetree_other.go`), and whether the doc comments of the platform files and of `sweepUserTemp` match the behaviour."
---
