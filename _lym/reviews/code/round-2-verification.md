---
round: 2
entries:
  - key: shellguard-imports-lymdirs-outside-leaf-set
    status: closed
    finding: F1
    reason: "c12c69520 drops the lymdirs import from shellguard (straylymdirs.go, rows_test.go allowlist, doc.go); StrayLymDirs.DirNames is filled by shuttleengine/config.go from lymdirs, and a23acff81 pins it"
  - key: change-description-says-landing-check-reads-worktree
    status: closed
    finding: F2
    reason: "_lym/landing/summary.md as fixed under c12c69520's F2 now states the head-tree and branch-point-tree rule, names the PathsAt seam and lists both tree test cases, matching landingshed/straylymdirs.go"
---
