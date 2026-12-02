---
round: 1
ledger:
    - key: legacy-number-loses-listed-status-before-launch
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: claude-config-module-name-declared-twice
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: account-forms-text-literal-auto
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: worktree-empty-letter-list-slips-refusal
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: list-write-refusal-untested-past-comparison
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: listing-cell-letter-form-belongs-to-sibling
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: account-json-gains-letter-out-of-scope
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: docs-outside-diff-still-describe-default-and-numbers
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: login-and-run-accept-auto-and-default
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hub-letters-test-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first review, so every key is new.
The keys map to F1 through F10 in order.
F1 to F3 are BLOCKING and F4 and F5 are MEDIUM design, so the loop continues.
F1 alone changes a contract: the legacy number must reach the engine in decimal form.
The rest are local corrections whose text the findings fix.
