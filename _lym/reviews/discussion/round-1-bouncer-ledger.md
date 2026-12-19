---
round: 1
ledger:
    - key: d2-loomcli-candidate-verdicts-deferred-to-plan
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d2-burler-function-omits-branches-and-order
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-cost-call-may-be-carried-unproven
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d2-d4-rows-asked-per-case
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d4-stencilpins-flow-has-no-home
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d2-encloseat-inline-precedence-copy
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d2-plain-error-loses-matchable-git-failure
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d5-fixture-deletion-ignores-tier0-readers
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: constraints-snapshot-zero-vs-no-tier1-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (first round, no prior ledger): 9 findings, all open.

- The main cluster is D2's extraction into pure functions: which `loomcli` candidates actually move (BLOCKING), what the `burlerengine` function must keep, and smaller gaps in the `planglyph` function and its error wrapping.
- The `stencilpins` flow's home in D4 depends on the verdict for the `loomcli` pin candidate.
- The remaining gating items are D6's cost measurement, which may measure nothing, and tests asked per case in D2 and D4.
- D5's fixture rule and the Constraints snapshot table are local corrections.
