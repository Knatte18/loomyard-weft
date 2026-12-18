---
round: 1
ledger:
    - key: card-fixer-body-restates-commit-rules
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: settle-live-fixer-skips-tree-check
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: fixer-edits-in-card-files-not-split-or-refused
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: tree-check-misses-committed-or-reverted-card-work
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-only-gatecli
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings, all open.

- The card fixer body carries its own copy of the gate fixer commit rules, and so misses the `Pattern-Departure:` trailer rule (BLOCKING).
- The check for uncommitted edits outside the card's work runs in `fixAndRerun` only, not where a later call settles a live fixer (MEDIUM, design).
- Fixer edits to files the card already touches still ride in the card's commit. This needs a ruling from the run's parent; none is on record (MEDIUM, decision).
- The tree comparison does not report card work that the fixer committed or reverted (LOW).
- The change description's blast radius is narrower than the diff (LOW).
