---
round: 1
entries:
  - key: drain-takes-new-sent-runs
    status: closed
    finding: F1
    reason: "8d0bcb71a (with 173f896dd, 6ed4baa3d): drain.go holds each hub through Hub.HoldRuns before ending its farm connections, and farmlisten admit/startRelaying refuse leases and runs while a hold is open (hold.go, drain.go)"
---
