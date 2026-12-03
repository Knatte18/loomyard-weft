---
round: 1
ledger:
    - key: runs-hub-registrations-not-package-level
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: chain-tip-member-landing-and-row-unasserted
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: pure-core-move-deferred-without-ruling
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: summary-opening-overclaims-coverage
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised four findings, none carried from an earlier round.
F1 is the only gating one: a BLOCKING design finding on lazily built hub registrations.
F2 and F4 are local corrections with text the findings fix.
F3 asks the run's parent to accept or build the deferred pure-core move.
