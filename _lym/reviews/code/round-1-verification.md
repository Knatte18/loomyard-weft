---
round: 1
entries:
  - key: in-process-loop-named-job-kills-driver-windows
    status: closed
    finding: F1
    reason: "249b6ebb1 sets Loop.InProcess = runtime.GOOS != \"windows\" at its one setter (internal/loomcli/drivewiring.go), so a Windows driver never runs runLoop or joins the named job; a different remedy than blanking JobName, documented on LoopSpec.InProcess; not run on Windows"
---
