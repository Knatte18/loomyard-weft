---
round: 3
entries:
  - key: reflog-mark-edits-moveownref-not-hostrunreason
    status: closed
    finding: F16
    reason: "No fix commit yet (uncommitted weft edit): card 4 Edit lists hostRunReason, The mark builds it as HostReflogMark + \": \" with moveOwnRef unchanged, and ImpactSummary says the same, matching hostgit.go's const."
  - key: own-branch-read-through-open-not-newtopology
    status: closed
    finding: F17
    reason: "No fix commit yet (uncommitted weft edit): card 4 The facts reads LoadConfig(ConfigDirs(l)) then NewTopology(cfg).PairOwnBranch with no Open of the pair, and Uses adds all three; Open stays listed for the test's Fabric.MergeContinue."
  - key: shim-reset-commit-or-path-passes-ref-move
    status: closed
    finding: F18
    reason: "No fix commit yet (uncommitted weft edit): card 7 IsCommit takes a RepoAt, --soft/--hard and a commit with a bare -- are the commit form, TestRead has the asked rows, and card 8 IsCommit hands on --git-dir and --work-tree."
---
