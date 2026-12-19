---
round: 1
ledger:
  - key: census-kept-answers-stale-under-other-writers
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: census-commit-first-changes-commitempty
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: census-top-calls-without-cheaper-form
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: clihelp-production-change-in-research-task
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: census-single-fetch-assumes-origin-upstream
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: census-ranks-8-and-12-overlap
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: clihelp-nil-args-unpinned-by-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: census-rev-list-count-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings: four MEDIUM, three LOW, one NIT.
The diff adds a git-call census report under `docs/research` with its index entry, and a nil-args fix in `clihelp`.
The review reports that the census totals and splits match the raw data.

The two gating items are about whether proposals the report calls behaviour-preserving really are.
One concerns answers kept across reads that exist to see another process's writes.
The other concerns running the commit before the index check in `CommitEmpty`.

The `clihelp` change is a decision for the run's parent; the missing nil-args test matters only if that change stays.
