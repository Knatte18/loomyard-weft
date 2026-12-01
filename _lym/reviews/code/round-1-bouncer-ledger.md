---
round: 1
ledger:
    - key: unset-leaves-zero-length-layer-file
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: empty-file-guard-races-load
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-test-empty-machine-file-reread
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-test-set-entries-rename
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-test-edit-restore-rename
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: listener-start-refusal-misnames-empty-file
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 raised six findings, all open.
F1 is the only gating one: `Unset` can leave a zero-length machine or hub file, which makes the listener's empty-file guard keep its last config for good.
Its fix changes what `Unset` writes, so it needs a fresh review.
F2 to F6 are local corrections: a second emptiness pass, three missing test rows and a clearer start-up refusal.
