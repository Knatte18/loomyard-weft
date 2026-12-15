---
round: 1
entries:
  - key: subtest-skips-inside-trun-on-windows
    status: closed
    finding: F1
    reason: "Commit 95d95e6ae wraps the AProjectInASubfolder_IsFormattedByItsOwnRuff t.Run in `if runtime.GOOS != \"windows\"` with a shell-script comment in step_integration_test.go, and the subtest body has no skip left."
---
