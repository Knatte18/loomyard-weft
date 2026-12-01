---
round: 2
ledger:
    - key: codebudgetzero-no-risk-overlay
      rounds:
        - 1
      status: resolved
    - key: perchhardcap-no-risk-overlay
      rounds:
        - 1
      status: resolved
    - key: changedpaths-rename-and-quoting
      rounds:
        - 1
      status: resolved
    - key: withriskbudget-git-failure-blocks-wiring
      rounds:
        - 1
      status: resolved
    - key: low-risk-leaves-gate-scope
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: profile-budget-only-two-keys
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: wire-risk-budget-untested
      rounds:
        - 1
      status: resolved
    - key: scope-own-nonmatching-row-missing
      rounds:
        - 1
      status: resolved
    - key: unknown-profile-way-forward-wrong
      rounds:
        - 1
      status: resolved
    - key: profile-budget-values-unvalidated
      rounds:
        - 1
      status: resolved
    - key: former-recipe-name-block-ignored
      rounds:
        - 1
      status: resolved
    - key: decode-and-degrade-paths-untested
      rounds:
        - 1
      status: resolved
    - key: summary-misstates-blocked-verbs
      rounds:
        - 1
      status: resolved
    - key: summary-blast-radius-too-narrow
      rounds:
        - 1
      status: resolved
    - key: docs-claim-budget-follows-commits
      rounds:
        - 1
      status: resolved
    - key: code-review-segment-literal
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: riskbudget-config-key-literals
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: withriskbudget-refusals-untested
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1's F1 to F4 and F7 to F15 are resolved; the review's `prior` list names each.
F5 carries into round 2 as F19 on `low-risk-leaves-gate-scope`, relabeled by the review from `decision` to `design` after the parent ruled it in scope.
F6 carries as F20 on `profile-budget-only-two-keys`, still a `decision` held by the parent with no added record entry.
Round 2 adds F16 (`code-review-segment-literal`), F17 (`riskbudget-config-key-literals`) and F18 (`withriskbudget-refusals-untested`), each BLOCKING with a fix the finding text already fixes.
