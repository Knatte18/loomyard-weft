---
round: 2
ledger:
  - key: two-arg-run-counted-as-subtest
    rounds: [1]
    status: resolved
  - key: moved-package-fails-test-count
    rounds: [1]
    status: resolved
  - key: other-task-rise-lifts-count
    rounds: [1]
    status: resolved
  - key: verify-stop-texts-omit-test-count
    rounds: [1]
    status: resolved
  - key: count-rise-drops-cost-baselines
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: budget-doc-comments-time-or-cost-only
    rounds: [1]
    status: resolved
  - key: overview-raise-cost-only
    rounds: [1]
    status: resolved
  - key: bug-entry-fragment-count-unconditional
    rounds: [1]
    status: resolved
---

Round 1 raised eight findings; round 2 reports seven of them resolved.
The one left is the cost-baseline effect of a test count rise.
The arbiter ruled that the one raise verb stays and that the test count section of `pattern/PATTERN-test-speed.md` must state the effect.
The code and the raise help match the ruling; the sentence in that section is still missing.
Round 2 raised no new finding.
