---
round: 1
ledger:
  - key: editor-save-of-off-cell-lost-in-unmarked-file
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unset-by-earlier-name-renames-then-fails
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: two-names-of-one-cell-change-verdict-at-reconcile
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-commit-restore-removes-marker-under-current-cell
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refused-default-layer-write-reconciles-hub-first
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: marker-prefix-comment-names-only-board
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised six findings, all still open.
The review reports the rename itself as complete and the edges around the marker as the problem: ways to write or remove a cell that go past the carry, and one failed-commit restore that removes the marker.
The one gating finding is the editor and menu save path, whose fix adds a new refusal and so needs a fresh review.
The review was by reading only; nothing was built or tested in this round.
