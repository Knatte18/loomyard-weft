---
round: 1
ledger:
  - key: resume-carry-disagrees-with-launch-row
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: pattern-config-layers-missing-beam-account
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: switchaccount-contract-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: carry-after-set-test-duplicate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: untested-cli-and-showaccounts-branches
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: prime-auto-row-unlogged-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: noncanonical-number-and-unusable-auto-unpinned
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: template-yaml-whitespace-edit
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
  - key: reference-doc-row-timing
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists.
The blocking finding is F1: the resume carry reads the row before the launch settles it, so the two can name different account directories.
F2 to F10 are documentation, contract-comment, test-coverage and whitespace corrections with their fix text given in the review.
