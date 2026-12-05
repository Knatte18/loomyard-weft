---
round: 1
ledger:
  - key: placement-mode-source-unpinned
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: place-window-version-skew
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-reed-window-arg
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, none of which recurs from an earlier round, since this is the first.
F1 asks for a test pinning the placement request's mode source.
F2 asks to change the Merge danger door to `one-way`.
F3 asks `place-window` to default `--placement` so an older supervisor's call still places.
F4 asks to correct the argument name in the overview's manual check.
Each fix is a local correction whose result the finding text states.
