---
round: 1
ledger:
  - key: cross-module-pass-no-target-file
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: whole-area-move-drops-unset-leaves
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: prepare-run-settings-move-vs-refuse
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: bare-scalar-loom-discussion-unowned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: failed-walk-loses-local-file
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: wrong-reconcile-command-for-board-dir
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: version-skew-ordering
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: pass-changes-reach-no-commit-list
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: emptied-loom-files-zero-byte
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d7-misses-two-pattern-rules
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: acceptance-criteria-name-no-tier
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: constraint-one-vs-d4-in-memory-move
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d5-bound-misses-single-pair-reconcile
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists to carry forward.
The cross-module pass is the centre of the findings: it has no target file where no seed runs (F1), moves whole areas instead of leaves (F2), misses the bare scalar `loom.discussion` (F4), and sits outside the walk's snapshot and commit lists (F5, F8).
F3 splits `PrepareRunSettings` read paths from the board's write path.
F6 and F13 correct the reconcile commands and callers D3 and D5 name.
F7 is the parent's call on ordering against `config-version-skew`.
