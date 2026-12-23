---
round: 1
entries:
  - key: zero-keepwarm-cap-removes-slot-wait
    status: closed
    finding: F1
    reason: "d08091aeb adds planSlotWait (parkwait.go), which falls back to DefaultAwaitCap on a zero cap; wiring.go:399 passes sharedPlanSlotWait, built on it and never below one second; the park wait stays on callerWaitCap and NewQueuedIndex's doc states a duration above zero."
  - key: join-parts-slot-wait-per-part
    status: open
    reason: "This entry records review finding F8 (join-parts waits a cap per part, rated LOW there), which is not among the BLOCKING findings listed for this verification, so it stays open."
---
