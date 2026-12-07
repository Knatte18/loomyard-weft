---
round: 1
ledger:
  - key: open-write-call-pattern-misses-forms
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: perl-capital-e-and-ruby-in-place-pass
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: package-doc-piped-heredoc-in-shell-c
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: comments-understate-script-file-flag-false-denies
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: edit-directive-omits-interpreter-route
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-guardrail-description-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 found gaps in what the interpreter-script route of the shell-edit guard refuses (write-call forms, inline and in-place flags),
and prose in the package doc, row comments, edit directives and overview that did not match the route.
