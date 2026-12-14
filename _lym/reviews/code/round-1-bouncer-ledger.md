---
round: 1
ledger:
  - key: repaired-hub-listed-under-old-farm-machine
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: throttle-read-before-farm-wait
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: throttle-slot-lock-ignores-priority-and-weighing
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: countersdoc-misses-farm-throttled
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: status-leaf-departure-trailer-missing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unreadable-throttle-record-read-three-ways
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: bar-refresh-only-on-click-and-clicking-hub
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-click-runs-verb-after-failed-cd
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: throttled-until-traced-only-with-choice
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings, all open.

The two gating ones concern which throttle a run gets: the hub's membership in farm machine records after a re-pair, and the moment the throttle is read relative to the farm grant.
The third MEDIUM is an open choice about the one-slot lock's ordering and its absence from the farm weighing.
The rest are small local corrections.
