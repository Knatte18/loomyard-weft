---
round: 1
entries:
  - key: unwaited-finished-sessions-unrecorded
    status: closed
    finding: F1
    reason: "4c644c23b adds Runner.StopFinishedStrand (records done and reports once) and calls it through StopEnded from awaitTerminal and gatefixer.Await; 1c1d5c13a extends it to the reclaim, respawn and recovery-removal stops."
---
