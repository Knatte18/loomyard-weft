---
round: 1
ledger:
    - key: area-trial-study-not-updated
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: socket-check-timeout-wrong-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: redfirst-checkout-timeout-read-as-missing-grant
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: hostgit-timeout-no-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: runcheck-deadline-tested-before-result
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unconfined-study-still-says-30s
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-unmeasured-probe-lengths
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1: the main path does what the board entry asks, by the review's account.
Open items are the study that reported the fault, three other callers of the check whose timeout advice is wrong or missing (socket check, red-first checkout, host git), one ordering point in `runCheck`, a second study figure and two points in the change description.
