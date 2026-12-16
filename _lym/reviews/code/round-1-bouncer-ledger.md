---
round: 1
ledger:
  - key: piecerrun-reused-strand-name
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: overview-tender-rules-omit-piecer
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: piecer-keeps-sandbox-reach
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: tendercli-doc-wrong-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings. The gating one is that PiecerRun reads two entries with one strand name as no match, which refuses a live piecer. The fix changes the lookup rule to take the latest entry, so it is design-wrong. The other four are local doc or code corrections whose text the findings fix.
