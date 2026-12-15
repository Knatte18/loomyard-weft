---
round: 1
ledger:
    - key: codeperchgate-test-only
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: landing-failure-recorder-assertions-lost
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: shed-recipe-spec-fixer-key-rows
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: guard-pass-notice-no-fixer-ran
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: haltfixeroverCaps-orphan
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: aligned-tip-leftover
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: landing-fixer-report-spec-parent-changes
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: test-speed-darn-guards-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: rubric-code-review-orphan-line
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (first round, no prior ledger): nine findings, F1 to F9, in the order above. F1 (BLOCKING) and F2 (MEDIUM) are gating design findings. The rest are spec, doc and leftover cleanups.
