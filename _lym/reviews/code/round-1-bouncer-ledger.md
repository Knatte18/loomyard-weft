---
round: 1
ledger:
    - key: rename-checks-key-name-from-literals
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: rename-check-missing-hub-env
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unchecked-hub-no-check-no-report
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: weaver-stuck-reason-clips-check-output
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: config-template-doc-misses-rename-checks
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: signal-killed-check-reads-as-exit-code
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 reviewed the new `language.rename_checks` runnability check.
The gating findings are the key name rendered from literals and the check's environment differing from the implementer strand's.
Whether an opt-in check meets the task's ask is a call for the run's parent.
The other findings concern refusal wording and length, a doc comment and the change description.
