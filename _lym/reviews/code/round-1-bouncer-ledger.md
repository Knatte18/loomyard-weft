---
round: 1
ledger:
  - key: absent-board-reads-as-no-hold
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: batch-hold-checks-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: status-spec-lacks-held-landing-wait
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: script-change-refused-beyond-d7
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: hold-wait-leaves-failed-queue-outcome
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: batch-member-hold-read-error-unlogged
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: replay-refusal-names-wrong-field
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pause-help-omits-held-landing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1, first ledger. The reviewer reports that each path which moves the parent for a task reads the holds under the parent lock, and that the declared `PATTERN-landing` change landed with its text.

The one gating item is the absent board file that reads as an empty board.
The other open items are a missing batch test, spec and help text that omit the held-landing wait, a queue outcome left behind by the wait, a missing log line, a misleading replay message, and a script-change refusal that the run's parent has to accept or drop.
