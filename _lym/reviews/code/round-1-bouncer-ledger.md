---
round: 1
ledger:
  - key: delta-hides-worktree-bytes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gatecli-doc-budget-rerun-slots
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gatecli-doc-listen-address
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: no-base-tree-layout-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: endrun-failed-empty-keeps-lease
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: broken-tree-store-unrecovered
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: caller-ignores-pack-bound
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: rerun-resends-first-run-data
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: file-headers-one-run-per-lease
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: bracketed-ipv6-listen-host
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised eleven findings, F1 to F11 in the order of the keys above, with no earlier ledger.
F1 and F4 are the gating ones: the delta misses worktree bytes that differ from the blob under filters or index flags, and no test pins the base-tree path end to end.
F5 is the door call in the change description; F2, F3 and F10 are stale docs and headers.
F6 to F9 are LOW robustness gaps in the farm's run directory, tree store, pack bound and budget re-run.
