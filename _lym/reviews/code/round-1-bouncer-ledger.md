---
round: 1
ledger:
  - key: reroute-cap-halt-flattens-report
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-should-be-one-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: logtail-empty-on-oversize-final-line
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-misplaces-ellipsis-cut
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings and no gating one, so the loop converged.
The reroute-cap halt is the one code path the line-structure goal did not reach.
The `logTail` edge case is the only design finding, at LOW.
The other two findings are wording errors in the change description: the merge door and the source of the `...` cut.
Every fix is spelled out in its finding.
