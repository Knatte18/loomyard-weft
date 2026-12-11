---
round: 1
entries:
  - key: gitrepo-staged-probes-ignore-gitlink
    status: closed
    finding: F1
    reason: "Commit 6b9cd0101 adds --ignore-submodules=none before the -- separator at merge.go:101, gitrepo.go:175, :231, :303 and reset.go:111, and adds the StageAllAndCommit submodule-bump row in gitrepo_test.go:277; commit 309aa252e drops the flag from ConflictedFiles after a scratch check."
---
