---
round: 1
entries:
  - key: relaunch-overwrites-guarded-links-before-repair
    status: closed
    finding: F1
    reason: "483daa660 calls repairGuardedLinks(run.state) in relaunchUnderAccount after stopForRelaunch and before prepareLaunch (accountrelaunch.go:302), and in relaunchForReprompt before engine.Prepare (relaunch.go:65), with relaunch test rows in 483daa660 and 96f569767"
  - key: new-link-tests-skip-on-windows
    status: closed
    finding: F2
    reason: "483daa660 moves both tests and their three helpers into accountlinks_linux_test.go, which only Linux compiles, with no runtime import or GOOS skip, and accountlinks_test.go is gone"
---
