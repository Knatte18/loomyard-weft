---
round: 1
entries:
  - key: nudge-wait-ignores-keep-warm-cap
    status: closed
    finding: F1
    reason: "a0b12fbb0 and 93c2d3f15: startPiecer bounds nudgeWait by KeepWarmCap(engine), wired in beamcli to shuttleengines.KeepWarmOn for the piecer role; a zero cap leaves it alone; doc.go and test match"
---
