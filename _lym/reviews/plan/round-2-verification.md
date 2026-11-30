---
round: 2
entries:
  - key: replay-flow-failed-read-after-pick-skips-restore
    status: closed
    finding: F16
    reason: "No fix commit, plan edit uncommitted in the records worktree: 06-replay-classification.md steps 5-6 ask the baseline for every Bolt replay, keep failed baseline/end reads and list ActionReplayRestore, record KindCommitsDropped before the end read, drop the weft end read, and add the TestReplayFlow rows."
  - key: pull-flow-fetches-before-early-weft-stops
    status: closed
    finding: F17
    reason: "No fix commit, plan edit uncommitted in the records worktree: 07-pull-verdicts.md step 3 ends a move-record or empty-marker stop with no FieldWeftFetch, matching pull.go's weftAnchorStopBeforePull, and TestPullFlow adds the row."
  - key: reconcile-sweep-scans-junctions-before-wiring
    status: closed
    finding: F18
    reason: "No fix commit, plan edit uncommitted in the records worktree: 11-reconcile-verdicts.md step 6 reads the desired and on-disk names in a second FieldSweepJunctions ask after the wire and scratch link, matching reconcile.go's repairPairWiring order, and TestReconcileSweepFlow pins it."
---
