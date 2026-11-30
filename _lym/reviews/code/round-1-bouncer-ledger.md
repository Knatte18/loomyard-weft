---
round: 1
ledger:
  - key: forcekill-test-pid-set-from-code-under-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: forcekill-test-late-child-precheck-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-claims-assertions-unchanged
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reapexittimeout-doc-misdescribes-reader
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The two gating findings are both in `internal/reedengine/downforcekill_integration_test.go`:
the moved force-kill test checks only pids from the engine's own snapshot, and it lost the check that the late child had not forked before `Down`.
The two LOW findings are wording: the change description's claim that the assertions are the same, and the `reapExitTimeout` doc comment.
