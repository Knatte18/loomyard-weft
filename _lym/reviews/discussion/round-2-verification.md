---
round: 2
entries:
  - key: d2-wake-restart-no-pure-function
    status: closed
    finding: F1
    reason: "906dce3b906: D2's sheddriver bullet stages the wake-restart decision into a new pure function with its own tier0 table (no-stamp, eleven-minute, five-minute, second-crash, failing-read), keeps the CompletedWake read on its drive.go branch, and gives repairCount and lastRestepAt their own rows"
  - key: d4-nil-wait-row-contradicts-shed-driver
    status: closed
    finding: F2
    reason: "906dce3b906: both sites, D4's sheddriver bullet and the D4 acceptance criterion, now except Wait from the nil rows and keep CommitRecords, matching PATTERN-shed-driver"
---
