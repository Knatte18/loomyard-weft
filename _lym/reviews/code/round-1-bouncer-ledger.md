---
round: 1
ledger:
    - key: first-write-check-misses-clone-path
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: research-study-outcome-not-updated
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: test-fixture-not-clone-produced-state
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: docs-misstate-new-hub-first-write
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: change-description-claims-unmade-fix
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1 raised five findings, all open.
The central one is that the first-write check sits in the hub reconcile walk, while the clone has already written and committed the hub-wide base files before that walk runs.
The test fixture, the docs wording and the change description findings all follow from that same premise about what a new hub's board holds.
The research study finding is independent: the study's preamble and index entry still say nothing has acted on it.
