---
round: 1
ledger:
  - key: call-level-build-once-not-demonstrated
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: failed-build-keeps-nothing-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: once-per-call-bounds-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: non-directory-build-entry-kept
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-layout-cleanup-leaves-mixed-tree
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-describes-build-every-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-protocol-number-in-test-message
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened the ledger.
The two MEDIUM findings are coverage gaps: nothing drives the call-id build key through a whole call,
and nothing pins that a failing build keeps nothing.
The rest cover handling of the kept build on the farm (a non-directory entry, a failed copy whose cleanup also fails),
the stated bounds of building once per call, `docs/gate-farm.md`, and a test failure message.
