---
round: 1
ledger:
  - key: cwd-resolution-background-loosened-unapproved
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: fmt-caller-cwd-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: prerun-reconcile-strict-cwd-gate
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lint-comments-findings-omit-worktree
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: prerun-error-comment-names-old-resolver
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 reviewed the change that lets `loom fmt` and `loom lint-comments` act on the code checkout from the records sibling.
The open items are one rule-loosening call for the run's parent, one missing test, two small behaviour gaps and one stale comment.
