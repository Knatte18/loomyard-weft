---
round: 1
ledger:
    - key: slowest-tests-dropped-when-only-tests-held
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: slowest-tests-tool-skipped-package-counted-whole
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: summary-omits-missing-cpu-seconds-cases
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: report-help-omits-reused-pass-exclusion
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised four findings, all open.
The two gating ones concern which tier runs record `slowest_tests`: held `//lym:only` tests stop the record on whole-tree calls, and a package with a tool-skipped test is still counted as run whole.
The other two are gaps in the change description and in the report command's help text.
