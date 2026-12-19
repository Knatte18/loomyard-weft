---
round: 1
entries:
  - key: cap-kill-in-tree-unreported-partial-report
    status: closed
    finding: F1
    reason: "65b608390: runPackageTimings fails on a signal-ended go test, RunMemoryCappedVia returns treeKilled, runRedundancyCapped logs it and reports a cap kill before the exit branch, and summary.md states both cases"
---
