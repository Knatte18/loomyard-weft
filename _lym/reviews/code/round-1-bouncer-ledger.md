---
round: 1
ledger:
  - key: move-reaped-with-starter
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: windows-isancestor-always-false
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-test-inpane-orch-survives
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: claude-accounts-doc-omits-handoff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: startaccountmove-doc-lost-facts
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger to carry forward.

- `move-reaped-with-starter` (F1): the detached move stays in the pane's process tree, so removing the orch's strand reaps it.
  Its fix changes the move's behaviour: it relaunches only once the starter has exited.
- `windows-isancestor-always-false` (F2): the in-pane hand-off never triggers on Windows.
- `no-test-inpane-orch-survives` (F3): the fixed behaviour has no test that would fail if it broke again.
- `claude-accounts-doc-omits-handoff` (F4) and `startaccountmove-doc-lost-facts` (F5): documentation consistency.
