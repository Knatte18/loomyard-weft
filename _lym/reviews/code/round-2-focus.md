---
round: 2
focus:
  - "internal/driftengine/spawn.go awaitStart and internal/driftcli/cli.go startMainCapture: does any wait that an agent blocks on, reached from the `lym drift capture` verb, end at the keep-warm resolver's cap as pattern/PATTERN-daemon-wakeups.md requires, including while the capture child sits queued for a gate slot?"
  - "internal/driftengine/spawn.go awaitStart: when a child's wait record appears and disappears inside the RecordWait window, is the window paused while the record exists and restarted after it leaves, so a healthy child that queued and left before expiry is never ended as a miss?"
  - "internal/driftengine/spawn.go queuedForSlot, endChildren and StartCapture: does one unparseable wait file hide a queued child, does a miss end a capture child that a concurrent start registered under the same owner, and can a child that records its start during the end's grace cause a second capture?"
  - "internal/driftengine/spawn_test.go TestStartCapture: does each branch of the queue wait (restart after leaving the queue, the interval's growth to its ceiling, an unreadable wait record, a failed fresh spawn after a miss) have a row that reaches it without a wall-clock sleep?"
  - "contracts/specs/loom-status-spec.md and pattern/PATTERN-shed-driver.md against internal/shedengine's StuckGateParent: do both documents describe the `gate-parent` cause that the status history records and the driver hands back as the parent's run question?"
  - "internal/sheddriver/lymsettle_test.go and internal/loomcli/driftwiring_test.go: is the run-question class of a gate-parent stop asserted, and is the Drift-Baseline spawn request's gate wait directory pinned?"
---

Round 2 reviews the whole range again from the code; each entry names where to look and the question to settle.
