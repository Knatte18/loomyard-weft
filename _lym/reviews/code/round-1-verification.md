---
round: 1
entries:
  - key: capture-queued-wait-no-keepwarm-cap
    status: closed
    finding: F1
    reason: "03a7ce487 and dc0e86080 add SpawnRequest.QueueCap and startQueued with ErrChildQueued in internal/driftengine/spawn.go, startMainCapture sets QueueCap from shuttleengines.KeepWarm and answers state queued, driftwiring.go leaves it zero, the daemon-wakeups pattern and a spawn_test row cover it, and both packages build."
---
