---
round: 1
ledger:
  - key: inherited-socket-port-unchecked
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: reexec-subtest-env-keys-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reexec-subtest-windows-port-gap
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: listener-env-missing-from-session-env-names
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: failed-setenv-leaks-duplicate-socket
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger.
The review approved the diff, which hands the listening socket to the replacement process.
It raised five local corrections, mapped in order F1 to F5 to the keys above, each with a fix stated in the finding text.
None is gating.
