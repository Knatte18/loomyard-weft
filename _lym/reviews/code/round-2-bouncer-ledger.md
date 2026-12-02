---
round: 2
ledger:
    - key: push-rejection-classes-uncovered
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: pattern-background-cites-deleted-tests
      rounds:
        - 1
      status: resolved
    - key: counting-run-unmarked-git
      rounds:
        - 1
      status: resolved
    - key: summary-says-tests-not-run
      rounds:
        - 1
      status: resolved
    - key: tautological-owner-tag-name
      rounds:
        - 1
      status: resolved
    - key: fatalf-off-test-goroutine
      rounds:
        - 1
      status: resolved
    - key: production-comments-name-deleted-test-uses
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: hubforge-comments-name-live-state-harness
      rounds:
        - 1
      status: resolved
    - key: empty-run-ledger-stand-in
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1's eight findings: six resolved, two still open.
The push test lacks an auth row (F9), and production comments in more engine files still name test uses no test makes (F10).
The fix for the push classes added a hand-written run ledger that stands in for the board, which `PATTERN-test-stand-ins` forbids (F11, BLOCKING).
The gone class is already held by `TestPush_BoardReplay` in `internal/boardengine`.
