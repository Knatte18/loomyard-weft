---
round: 1
ledger:
  - key: outsider-mark-per-issue-separate-read
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: config-events-import-cycle
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d2-refusal-test-per-case
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: held-set-misses-backlog-while-full-off
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: label-only-upsert-adds-bug
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: orch-triage-line-sender-unchecked
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: board-lock-no-timeout-github-under-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: replay-loss-event-no-writer
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: uncommitted-event-line-blocks-pulled-writes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: intake-record-lacks-strand-name
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: refused-fold-way-forward-is-creel
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d9-status-writes-unclassified
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: empty-vs-absent-seen-set
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: orch-promotes-note-marked-after-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d9-criterion-entry-on-config-event
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: role-autonomy-orch-files-no-task
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

# Cross-round ledger, after round 1

Round 1 is the first round, so no earlier ledger entry carries forward.
Every finding of the round is open, one key each.

Findings F1 to F16 map in order to the keys above.
The three BLOCKING ones are the per-strand outsider mark (F1), the `configengine` to `hubevents` import cycle (F2),
and the per-refusal tier1 test (F3).
F3's fix only drops a criterion and adds a step to another test, so it is mechanical.
The design-class MEDIUM findings F4 to F9 each change a decision and need a fresh review.
