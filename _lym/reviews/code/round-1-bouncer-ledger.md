---
round: 1
ledger:
  - key: read-gate-no-persist-check-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-claims-dropped-farm-rows-covered
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised F1 (`read-gate-no-persist-check-dropped`) and F2 (`summary-claims-dropped-farm-rows-covered`).
F1 gates the loop.
Both fixes are local corrections whose text the review already states.
