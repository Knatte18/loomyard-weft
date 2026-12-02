---
round: 1
entries:
  - key: rename-old-ahead-test-hand-written-scope
    status: closed
    finding: F1
    reason: "Commit 079e647dc drops the hand-written AheadScope; the no-head subtest in internal/planglyph/handle_test.go now builds the scope with AheadCreates from a parsed dependency fixture and asserts two rename-old-unresolved findings containing 'rename it once that dependency merges'."
---
