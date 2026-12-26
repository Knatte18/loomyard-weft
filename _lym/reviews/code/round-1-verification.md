---
round: 1
entries:
  - key: machine-start-dev-build-row-fakes-desktoplauncher-error
    status: closed
    finding: F1
    reason: "8cfad59f7: the dev build row in internal/machinecli/start_test.go stamps buildinfo.ChannelDev, restores it in Cleanup and takes the real desktoplauncher.Locate; that row and its test function no longer call t.Parallel, and the comment above says so"
---
