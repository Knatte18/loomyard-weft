---
round: 1
entries:
  - key: cancelflow-replay-installed-before-hub-copy
    status: closed
    finding: F2
    reason: "f5bde201f swaps the two lines: internal/battencli/cancelflow_integration_test.go:129 runs copyRegistered(t, &threePairHub) and line 130 then runs boardkit.InstallReplay(t), the file's only hub copy."
---
