---
round: 1
ledger:
  - key: reader-failure-refuses-task-start
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: run-profile-and-run-settings-unread
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: ahead-check-launches-first-session
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: empty-or-non-string-model-spec-reserved
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: discussed-flag-without-stored-record
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: codex-writer-reserves-claude-session
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: llm-driver-session-takes-reservation
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: discussion-seat-inline-model-key
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened every key above.
The common thread is the first-session reader behind the account reservation at task start.
It can refuse a start where it should only tune a rating,
and in several cases it predicts a kind or model other than the one the run's first launch records:
unread run settings, a planned-ahead dependency check, an empty model setting, a missing stored decision record,
a non-Claude writer model and an llm driver.
The remaining key is a leftover inline model key on the discussion chair seat.
