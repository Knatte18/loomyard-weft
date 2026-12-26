---
round: 1
ledger:
  - key: branch-switch-message-empty-branch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-asserts-own-package-calls
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review approved the diff and raised two local findings.

- `branch-switch-message-empty-branch` (F1): `internal/shedarbiter/edits.go`, `readEdits`, formats an empty branch name for a detached HEAD.
- `test-asserts-own-package-calls` (F2): `internal/shedarbiter/call_test.go`, `TestCall_Edits`, the `spawnDetached` block asserts that two reads were not made.
