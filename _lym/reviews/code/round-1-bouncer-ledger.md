---
round: 1
ledger:
    - key: heredoc-shell-runner-outside-opening-line
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: heredoc-unquoted-body-substitution-unread
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: heredoc-misread-delimiter-hides-rest
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: shell-code-runner-detection-gaps
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: heredoc-rule-prose-disagrees-with-code
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: heredoc-compound-comment-eval-source
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened six findings on the change that skips here-document bodies in the git mutation audit.
Four are design gaps in which the audit no longer reads a git mutation that bash would run.
They concern where a shell runner may sit, substitutions in unquoted bodies, delimiters the audit misreads, and the set of recognised runners.
The other two are wrong or mismatched comments and docs.
