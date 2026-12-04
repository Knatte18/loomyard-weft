---
round: 1
ledger:
  - key: farm-after-runs-incomplete-proof
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: sent-gotmpdir-passes-through
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-memory-cap-figure-in-comments
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-farmserve-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cancel-race-group-kill-untested
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: dotnet-skips-removable-without-ruling
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: failed-starttime-read-skips-group-kill-silently
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists.
The one MEDIUM finding is a `decision` the run's parent rules; no `design` finding reaches MEDIUM.
