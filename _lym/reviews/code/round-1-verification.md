---
round: 1
entries:
  - key: park-wait-gates-checked-once
    status: closed
    finding: F1
    reason: "c4ce6e2e6 adds refuseRestart (pause, owner, act rule); resumeCmd's loop runs it before every attempt, spawnOrAwaitPark after each pause before relocking; both tables have a pause-during-wait row"
---
