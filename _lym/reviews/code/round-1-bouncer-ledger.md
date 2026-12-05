---
round: 1
ledger:
  - key: farmwire-doc-stale-drain-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmserve-draining-doc-stale-drain-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-slots-doc-says-farm-offers-count
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-omits-gate-build
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four LOW consistency findings: three doc lines the diff left stale after the drain rule changed (F1, F2, F3), and the change description's blast radius (F4).
None is gating, so the loop converged in round 1.
