---
round: 1
ledger:
  - key: repeated-line-list-growth-bound-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: heddle-carrier-list-lacks-fragment
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: background-lacks-include-or-name-rule
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: phrase-table-case-contract-wrong
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: jobphraserows-comment-garbled
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review approved the diff with five findings, none gating.
All five are local text or comment corrections whose result the finding text fixes.
They concern the one-job-text pattern background (growth bound of the repeated-line list, the include-or-name rule), the heddle-instructions carrier list, and two comments in `contracts/stencils/jobtexts_test.go`.
