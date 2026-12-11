---
round: 1
ledger:
  - key: gate-report-omits-farm-first
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: placement-trace-omits-farm-first
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: placeon-comment-stale-value-list
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: readfarmsetting-unreachable-error-branch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings and none is BLOCKING.

- `gate-report-omits-farm-first` (F1) is the one gating finding.
  The run record carries `farm_first`, but `lym gate report` reads no placement field, and the change description says the report shows it.
  It is marked `design-wrong` because its fix adds a new count to the report's output and help, with a test row, and parts of that fix are marked unverified by the reviewer.
- `placement-trace-omits-farm-first` (F2), `placeon-comment-stale-value-list` (F3) and `readfarmsetting-unreachable-error-branch` (F4) are local corrections that the finding text fixes in full.

The reviewer also rejected one lens finding, on the run record's `farm_first` reflecting the last weighing, as existing design.
