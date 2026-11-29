---
round: 1
ledger:
  - key: queue-move-guard-admits-non-orch-agents
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: released-replay-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: new-task-release-stamp-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: self-merge-drops-release-stamp
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: undated-task-sorts-to-queue-head
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: not-queued-refusal-wrong-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: queue-missing-from-board-skill-docs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: queue-move-test-rows-missing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cli-queue-success-rows-missing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-understates-mixed-binaries
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: move-to-last-stamps-past-now
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 found the diff makes the change asked for, with nothing BLOCKING.
The open items are the queue move's session guard, gaps in the tests of the release stamp, its replay and the queue move,
edge cases of the stamp and the ordering, and documentation and change-description accuracy.
