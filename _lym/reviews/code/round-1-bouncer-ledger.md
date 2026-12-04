---
round: 1
ledger:
    - key: stopclass-actions-test-only-export
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: triage-old-record-seen-sets-kept
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: stalewalk-board-clean-assertion-narrowed
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: autonomy-on-condition-stale-name
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised four findings, F1 to F4, in the order of the keys above.
F1 moves `Actions` out of production into `export_test.go`.
F2 changes first-triage handling of an older record's seen and due-listed sets, a behaviour change that needs a fresh look.
F3 restores the board's clean check in `TestEnsure_StaleWalk`.
F4 renames `autonomyOnCondition`.
