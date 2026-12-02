---
round: 1
ledger:
    - key: risk-profile-meaning-change-no-reinterpretation
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: codekeypath-hand-built-key-name
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: template-comment-bare-leaf-key-names
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: applycodeprofile-drifts-from-load-checks
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: applycodeprofile-refusals-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: runprofile-doc-budget-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: loomcli-doc-risk-budget-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: non-mapping-loom-code-ignored
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised nine findings, none carried from an earlier round.
The risk profile now lays every `loom.code` key, and the open work is the missing reinterpretation for hubs that already name a risk profile (F1), two key-name rendering breaches (F2, F3), validation drift and its missing test rows (F4, F5), stale docs and a wrong merge-danger door (F6, F7, F8), and a silently ignored non-mapping `loom.code` (F9).
