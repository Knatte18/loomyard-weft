---
round: 1
ledger:
    - key: unreadable-record-test-hand-writes-hubregistry-record
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: other-hubs-wiring-into-reed-verbs-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: locked-query-read-of-other-places-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: regrid-doc-sentence-undercounts-grid
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: otherboltdirs-doc-claims-zones-are-kept
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-overstates-what-flow-tests-pin
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: state-dir-fallback-untested
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 opens the ledger.
The gating items are both about tests:
one writes another module's record by hand, and nothing pins that the reed verbs pass the other hubs' Bolt checkouts.
The rest are smaller coverage gaps and wording in doc comments and the change description.
The review reports no defect in the placement behaviour itself.
