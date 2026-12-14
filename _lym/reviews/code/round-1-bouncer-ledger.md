---
round: 1
ledger:
    - key: recur-settable-by-any-session
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: recurring-filing-no-settlement-row
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: filed-task-drops-outsider-mark
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: done-recurring-note-keeps-filing
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: rename-skips-recurring-slug-limit
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: recurring-sketch-note-never-files
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: triage-docs-omit-recurring-exclusion
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised seven findings on the recurring-note feature, all still open.

The two BLOCKING ones concern authority: who may set `recur`, and whether the unattended filing and release is settled by `stopclass`'s table.
Both fixes change a contract, so their new text needs a fresh review.

The three MEDIUM ones are gaps in the filing's handling of note state: the outsider mark, the done status and rename.
The two LOW ones are a sketch note that can never file and two package docs that omit the triage exclusion.
