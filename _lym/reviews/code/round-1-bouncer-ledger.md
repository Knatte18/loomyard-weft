---
round: 1
ledger:
    - key: cold-fixer-log-tail-carries-budget-line
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: bisect-batch-budget-only-giveup-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: webster-verify-docs-omit-budget-only-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-less-than-diff-breaks
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: tautological-budget-only-expectation
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
First round; no prior ledger.
The BLOCKING finding is that a mixed verify result with an opaque failure puts the log tail, budget line included, into the Webster and Weaver cold verify fixers' report.
The MEDIUM finding is that no test reaches the bisection's budget-only give-up.
Three LOW consistency findings cover the `lym webster verify` docs, the change description's blast radius, and a tautological test expectation.
