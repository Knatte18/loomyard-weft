---
round: 1
ledger:
  - key: pytest-no-results-file-passes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: recordings-name-no-pytest-version
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings.
F1 maps to `pytest-no-results-file-passes`: `invocationResults.finish` returns early when the temp directory could not be made, so a pytest invocation passes with zero tests.
F2 maps to `recordings-name-no-pytest-version`: `internal/gatecli/testdata/junit/sources.txt` lines carry no pytest version.
Both fixes are local corrections whose result the finding text already fixes.
