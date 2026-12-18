---
round: 1
ledger:
  - key: run-moved-on-counts-same-row-history
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: orch-role-note-promise-overbroad
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: take-up-step-loses-step-on-failed-write
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: run-relay-background-board-writes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: operator-step-note-doc-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: close-user-note-reports-closed-when-absent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: deps-verb-doc-filing-only
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: step-inner-backtick-breaks-note-body
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 (first ledger): eight findings, all open. The one gating item is the HistoryLen rule in runMovedOn (F1, MEDIUM design), which closes a note on a same-row halt, failure or goto. Its fix changes the RunStatus contract, so it needs a fresh review. The other seven are local corrections whose text fixes the result.
