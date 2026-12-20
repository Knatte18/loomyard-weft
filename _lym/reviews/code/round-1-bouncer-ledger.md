---
round: 1
ledger:
    - key: wsl-ram-root-stuck-at-least-size
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: meminfo-path-literal-in-windows-script
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: step1-can-lower-wsl-memory
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: ram-root-set-size-no-upper-bound
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: merge-danger-understates-wslconfig-rewrite
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: step9-failed-df-writes-invalid-record
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: ram-root-size-check-exact-equality
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: peer-doc-note-verbs-omit-ram-root
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gate-status-ram-root-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: ram-root-set-tent-strand-stance
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: unfit-warning-not-cleared-on-success
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: fakeroot-doc-omits-size
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: doc-comments-name-other-symbols
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised 13 findings, all open: 2 BLOCKING, 3 MEDIUM, 5 LOW, 3 NIT.

The review reports the own-user native Linux path as meeting the Goal.
The weight is on the WSL path: the root stays at the least size, step 1 can lower WSL's memory, and the script repeats the meminfo path as a literal.
Apart from WSL, the `ram-root` verb accepts a size larger than the machine's memory.
