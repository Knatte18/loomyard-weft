---
round: 1
entries:
  - key: floor-rule-in-engine-untested
    status: closed
    finding: F1
    reason: "00ac2553a, reshaped by 71780dfa1: fabriccore.EndedWalkFloor in endedrun.go holds the twin/one-outside-parent/none choice, replay.go endedWalkFloor only reads first parents, both bolt.go callers are as before, and TestEndedWalkFloor pins the asked cases at tier0"
---
