---
round: 1
ledger:
    - key: engine-tests-deleted-without-core-row
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: prime-code-refusal-reads-branch-for-owed-only
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: goal-not-reached-rules-remain-in-engine
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: loosened-assertions-no-trailer
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: board-write-file-written-assertion-lost
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-pull-reflog-test-doc
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stale-junction-pattern-header
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: engine-delegates-of-moved-rules
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: identity-function-as-core-rule
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-line-counts-off
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first review, with no prior ledger.
F1 is the one BLOCKING finding: a method gap where deletions were matched to core rows by hand without checking the row inputs reach the deleted assertion.
F2 is a behaviour regression in `PrimeCodeRefusalStands`.
F3 is the parent's decision on whether the partial move is accepted.
F4 to F10 are LOW or NIT cleanups; F7 depends on whether F1's restore of `TestStatus_ReportsOptionalJunctionUnhealthy` lands, and F9 relies on F1's restored SkipPush row.
