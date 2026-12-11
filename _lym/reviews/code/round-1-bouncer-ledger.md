---
round: 1
ledger:
    - key: research-preamble-not-updated
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: anchor-resume-refuses-unstaged-move-leftovers
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: board-tip-test-row-passes-for-other-reason
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: killed-anchor-move-resume-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: anchor-resume-accepts-unpartnered-staged-changes
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: droplocal-removes-untracked-before-tip-recheck
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: droplocal-window-between-head-read-and-reset
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: remove-origin-test-name-misdescribes-case
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised eight findings: one BLOCKING, three MEDIUM and four LOW.

The anchor resume rule (`UnaccountedMoveChanges`) is the main cluster.
It refuses unstaged states the move itself can leave, it accepts some staged changes the move may not have made, and no test drives a killed move through its resume.

`DropLocal` has two open points on its tip re-check: its place after the untracked-file removal, and the window before the reset.

The rest are a stale study preamble and index entry, a test row that does not reach the path it names, and a misnamed test.
