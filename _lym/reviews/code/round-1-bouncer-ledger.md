---
round: 1
ledger:
    - key: codebudgetzero-no-risk-overlay
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: perchhardcap-no-risk-overlay
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: changedpaths-rename-and-quoting
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: withriskbudget-git-failure-blocks-wiring
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: low-risk-leaves-gate-scope
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: profile-budget-only-two-keys
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: wire-risk-budget-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: scope-own-nonmatching-row-missing
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unknown-profile-way-forward-wrong
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: profile-budget-values-unvalidated
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: former-recipe-name-block-ignored
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: decode-and-degrade-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-misstates-blocked-verbs
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: docs-claim-budget-follows-commits
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 maps F1 to F15 in order onto the keys above.
Gating: F1 (BLOCKING) and F2, F3, F4, F7, F8 (MEDIUM), all class `design`.
F5 and F6 are `decision` findings awaiting the parent's ruling; they do not gate.
No finding was relabeled.
No earlier ledger exists, so nothing is carried forward.
