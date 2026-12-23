---
round: 1
ledger:
  - key: parent-tips-relation-unasserted
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: up-to-date-merge-record-read-uncovered
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: change-description-removed-tests-account
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: replay-row-expected-from-production-helper
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: removal-driver-unused-localmode-copy
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (first round, review verdict APPROVED). The cut matches the board entry: all changed files are in `internal/fabriccore` and the only production edit is a comment.

Open items:
- Two guarded outcomes lost their last row: the parent-tips relation, and reading an up-to-date merge off its record.
- The change description in `_lym/landing/summary.md` is incomplete or wrong on which functions and cases lost cover.
- One replay row takes its expected refusal from the production helper.
- One removal test driver copies a field no row sets.
