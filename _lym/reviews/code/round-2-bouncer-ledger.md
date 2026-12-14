---
round: 2
ledger:
  - key: repaired-hub-listed-under-old-farm-machine
    rounds: [1]
    status: resolved
  - key: throttle-read-before-farm-wait
    rounds: [1]
    status: resolved
  - key: throttle-slot-lock-ignores-priority-and-weighing
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: countersdoc-misses-farm-throttled
    rounds: [1]
    status: resolved
  - key: status-leaf-departure-trailer-missing
    rounds: [1]
    status: resolved
  - key: unreadable-throttle-record-read-three-ways
    rounds: [1]
    status: resolved
  - key: bar-refresh-only-on-click-and-clicking-hub
    rounds: [1]
    status: resolved
  - key: farm-click-runs-verb-after-failed-cd
    rounds: [1]
    status: resolved
  - key: throttled-until-traced-only-with-choice
    rounds: [1]
    status: resolved
---

Round 1 raised nine findings.
Round 2 reports eight of them resolved and raises one finding, which carries the ninth.

The open key is the one-slot lock's ordering and its absence from the farm weighing.
The rulings chose to keep that behaviour (option a) and to state it in the `holdThrottleSlot` doc comment and in the throttle section of `docs/gate-farm.md`.
The choice is therefore settled, and what remains is writing that statement in those two places.
