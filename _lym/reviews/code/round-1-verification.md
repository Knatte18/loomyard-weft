---
round: 1
entries:
  - key: farmserve-aside-dir-name-outside-lymdirs
    status: closed
    finding: F1
    reason: "Commit e20d8eb4b removed asideReleasePattern (no remaining reference in the tree), and promotePrevious in internal/farmserve/release.go:491 now calls os.MkdirTemp(installDir, lymdirs.FarmUpdatePrefix+\"*\"), so removeUpdateLeftovers sweeps it."
---
