---
round: 1
ledger:
  - key: finalize-api-error-stall-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: shuttle-run-prints-apierror-without-deathcause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-shed-not-shuttle
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings and no prior ledger exists.
F1 (`finalize-api-error-stall-untested`) is the gating one: no test drives `finalize` to a died outcome after an API-error stall.
F2 (`shuttle-run-prints-apierror-without-deathcause`) asks `lym shuttle run` to print `deathCause` beside `apiError` and the change description to say so.
F3 (`blast-radius-names-shed-not-shuttle`) asks the change description's blast radius to read `shuttle`.
Each fix is spelled out in the finding, so all three are mechanical.
