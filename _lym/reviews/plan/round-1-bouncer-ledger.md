---
round: 1
ledger:
  - key: no-line-budget-for-d1-goal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: card8-moved-posix-steps-lack-windows-skip
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: card1-rig-leaves-helpers-outside
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cost-report-keeps-two-compute-tests
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: convergence-report-keeps-many-compute-tests
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: card11-keeps-wording-pin-d5-names
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: test-count-figures-miss-run-calls
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cards-11-14-missing-after
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card2-computed-path-empty-share-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card5-boundary-field-cannot-carry-replace
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card10-leaves-farmlink-file-with-one-helper
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: eleven findings, none BLOCKING, six MEDIUM, five LOW. All are new and open.

The gating ones are the missing line budget for the test-line goal, the Windows skips for the steps card 8 moves, and the helpers card 1's rig leaves in flow files. Two decision findings need the parent's ruling: the reading of D4's one-Compute-test sentence, and card 11 keeping a test that D5 names for deletion.

The review left parts of the test coverage, count figures, deletion covers and moved bodies unread.
