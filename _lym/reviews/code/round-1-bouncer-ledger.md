---
round: 1
ledger:
  - key: row-name-unset-at-three-spawn-sites
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-root-cause-trailer-on-bug-fix
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: sessionkind-helper-test-redundant
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, all open.
F1 maps to `row-name-unset-at-three-spawn-sites`: the PR-Review session, the merge conflict resolver and the Friction-Reflect reflection agent leave `RowName` empty.
F2 maps to `no-root-cause-trailer-on-bug-fix`: the bug fix lacks a `Root-Cause:` trailer.
F3 maps to `sessionkind-helper-test-redundant`: `TestSessionKind` duplicates public-surface coverage and leaves the `Prepare` wiring unpinned.
