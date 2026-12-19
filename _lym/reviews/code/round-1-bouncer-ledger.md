---
round: 1
ledger:
    - key: bolt-checkout-refused-on-subdirectory-hub
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: half-created-pair-never-resolves
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: refusal-way-forward-wrong-for-missing-sibling-or-blank-marker
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: named-worktree-writers-still-use-root
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: change-description-overclaims
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: orphaned-records-sibling-refused
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: package-doc-omits-old-suffix-hub-loss
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 reviewed the refusal of an unrecorded anchor on a subdirectory-anchored hub.
The refusal also hits worktrees that have no marker and never will: the `_bolt` checkout, a pair whose create was killed before its records sibling was made, and an orphaned records sibling.
Its message gives a way forward that cannot be followed when the sibling is absent, and calls a blank marker absent.
In the other direction, `NamedWorktree` callers still place files at the root of an unmarked worktree on disk.
The change description and the package doc do not match this behaviour.
All seven findings are open.
