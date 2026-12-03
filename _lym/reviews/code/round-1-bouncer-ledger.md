---
round: 1
ledger:
    - key: research-preamble-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: gate-host-farm-claim-wider-than-code
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: stays-local-line-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unreachable-counter-case
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: doc-lines-break-antecedent
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings, all open: the research study's preamble and index entry (F1, BLOCKING), the doc and comment claim for `beam.gate_host` (F2), the missing regression row for the printed line (F3), the unreachable counter case (F4) and the misplaced doc lines (F5).
