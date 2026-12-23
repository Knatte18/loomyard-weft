---
round: 1
ledger:
  - key: failed-format-commit-leaves-files-dirty
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unasked-formatter-change-not-put-back
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: fixer-guards-judge-formatted-tree
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: live-fixer-settle-leaves-tree-record-stale
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: reply-mark-claims-run-decides-result
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-format-docs-describe-row-end-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: live-fixer-formatting-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: commit-message-comment-names-one-maker
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The review found the three goal points built, with its findings on the failure and edge paths of the new fixer formatting, on the wording of the reply's mark, and on prose the change made stale.

The two gating keys are both in `formatFixerEdits` (`internal/gatecli/fixerformat.go`), which lacks handling that the format step in `internal/sourceformat/step.go` has: putting files back after an unlanded commit, and putting back files a program changed without being asked.
The review did not run the check that rustfmt rewrites files it was not given.
