---
round: 1
ledger:
    - key: hand-written-gatecli-output-in-tests
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: unmoved-parent-merge-climbs-ladder
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: rewritten-report-head-is-merge-commit
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: shortage-label-hides-test-failures
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
---
Round 1 raised four findings, all open. No finding was relabelled.

- `hand-written-gatecli-output-in-tests` (F1): new rows in `internal/weaverengine/run_test.go` spell out text `internal/gatecli` prints, against `PATTERN-test-stand-ins`. The proposed fix moves cases to the real gate in tier1 and leaves points unverified.
- `unmoved-parent-merge-climbs-ladder` (F2): a conflicting or refused baseline merge under an `OK` report counts as a failed attempt instead of stopping for the parent.
- `rewritten-report-head-is-merge-commit` (F3): the re-prompt asks for the merge commit as `head_sha`, so the parent's changes count as the batch's.
- `shortage-label-hides-test-failures` (F4): `unfixableCause` halts on a shortage marker even when the run holds real test failures.
