---
round: 1
ledger:
  - key: test-file-header-omits-owed-tag-push
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1).
The file header of `internal/fabricengine/remoteteardown_integration_test.go` does not name the push of owed archive tags that the new test row drives.
The finding text fixes the result: one added sentence in the file-level comment.
