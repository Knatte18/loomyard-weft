---
round: 1
ledger:
    - key: redfirst-table-hand-builds-verifytree-result
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: shedadapters-rule-tables-skip-branches
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cancelled-state-read-gate-unheld
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: figures-deleted-test-list-incomplete
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: figures-wrong-holder-for-awaiting-read-gate
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: deleted-tests-missing-loosened-check-trailers
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: shedverbs-step-test-header-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: new-table-tests-missing-headers-and-docs
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: step-constant-groups-uncommented
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: figures-shedrecipe-line-count-mismatch
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised ten findings, all open.
The review reports that the production rule moves keep behaviour; the findings are in the tests and in the run's record of the cut.
The three gating ones are a rule table that hand-builds another module's result, rule tables that skip branches, and a valid run state whose acceptance by the read gate no `shedengine` test shows.
The review ran no build or test, and it marks the proposed new rows for the first and third as unverified.
