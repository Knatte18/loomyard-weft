---
round: 1
ledger:
    - key: unreadable-snapshot-errors-no-way-forward
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: split-plan-part-gate-ignores-snapshots
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: no-gate-test-for-snapshot-member-glyph
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: rename-old-side-from-snapshot-unresolved
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: skip-switch-keeps-stale-ahead-scope
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-test-for-snapshot-without-plan-dir
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: plan-write-snapshot-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: assertions-on-static-stencil-prose
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised its findings around the plan-ahead snapshot exemption.
The BLOCKING one is that the errors for an unreadable snapshot or plan-ahead record name no way forward.
Two gaps concern where the exemption does not apply: the split-plan part gate, and the Old side of a Rename pair.
The second needs a choice between stating the gap and building the derivation from the snapshot plan.
The rest are test coverage, one stale-scope edge in `ValidatePlan` and two assertions on stencil prose.
