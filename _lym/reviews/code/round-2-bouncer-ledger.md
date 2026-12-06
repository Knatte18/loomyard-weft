---
round: 2
ledger:
    - key: junit-recordings-hand-edited-path
      rounds:
        - 1
      status: resolved
    - key: farm-roundtrip-test-never-passed
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: managed-python-skip-misnames-uv-failure
      rounds:
        - 1
      status: resolved
    - key: gate-closure-empty-records-panic
      rounds:
        - 1
      status: resolved
    - key: class-parametrized-no-tier0-reader-test
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1's recordings, managed-Python skip and gate-closure panic findings are resolved.
`farm-roundtrip-test-never-passed` stays open and held by the parent: the test passed once before its last edit and was skipped in the last tier1 run.
Round 2 adds `class-parametrized-no-tier0-reader-test`: `TestReadJUnitResults` needs a row for `class-parametrized.xml`; the review text gives the row's values.
