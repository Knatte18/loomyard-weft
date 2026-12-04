---
round: 1
ledger:
    - key: test-toolchains-flag-name-declared-twice
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: shared-build-store-not-built
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: serving-run-live-lock-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: store-lock-wait-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so no earlier ledger exists.
F1 is the `-test-toolchains` flag name written twice.
F2 is the shared build store the board entry asks for, left to the parent.
F3 and F4 are missing tests for the serving `Run`'s shared live lock and for `storeToolchain`'s wait on the store lock.
