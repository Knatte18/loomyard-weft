---
round: 1
entries:
  - key: hand-over-counted-as-halt
    status: closed
    finding: F1
    reason: "2631ce49e and 27b2d92b9: classOf in stopidentity.go classes every hand-over stale-build before any other case, handOver keeps that class, and TestGoDriver_HandBackClassOfAStop pins class, nil history index and 0 halts."
  - key: precondition-unmet-halt-points-at-earlier-entry
    status: closed
    finding: F2
    reason: "2631ce49e: haltEntryIndex returns nil for a precondition-unmet stop when Deps.PreconditionHaltsLeaveNoEntry is set, which loom (the only shed setting Restore) does; batten's Halt Stuck keeps its own entry; TestGoDriver_PreconditionHalt pins 1 halt, no RecordHalt call and facts on the stop record."
---
