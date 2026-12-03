---
round: 1
ledger:
  - key: accounts-reference-stale-account-rows
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: overview-stale-account-rows
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hubaccount-name-doc-names-board-files
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-gate-slots-reason-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round and has no prior ledger.
F1 and F2 are docs that still describe the removed README account rows.
F3 is a stale field doc on `HubAccount.Name`.
F4 is a change description reason for keeping the gate slots row that the code does not bear out.
All four are local text corrections the findings already spell out.
