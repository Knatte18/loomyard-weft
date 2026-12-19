---
round: 1
entries:
  - key: goos-runtime-skips-replace-build-constraints
    status: open
    finding: F1
    reason: "d069996ab and 482c865d6 remove the runtime.GOOS skips, but F1 also asks for OS-bound entries declared in per-OS files and testCheckTmuxFloorNoProbeOnWindows moved back to a _windows_test.go file; both are still in unconstrained files, filtered at run time by boundTo/runBound (the Windows-only test stays in internal/reedengine/tmuxfloor_test.go)"
---
