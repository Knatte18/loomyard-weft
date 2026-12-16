---
round: 1
ledger:
  - key: done-project-account-case-cannot-fail
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: boardview-comment-overstates-readme-agreement
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: renderorder-comment-names-readme-order
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: view-test-header-omits-markdown-board-files
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (review verdict APPROVED) raised four consistency findings, none gating.
The keys map to the review's findings in order, F1 to F4.

- F1: a table case in `beammodes_test.go` asserts the absence of a done project's account from a README that no longer holds a done row.
- F2: comments in `view.go` on `BoardView` and `ViewEntry.Section` claim more agreement with the README than holds for an open entry in a done project.
- F3: the `RenderOrder` doc comment in `layer.go` still calls its order README order.
- F4: the `view_test.go` file header leaves out the markdown board files subtest.
