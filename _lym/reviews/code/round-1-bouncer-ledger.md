---
round: 1
ledger:
  - key: record-only-upsert-records-no-event
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: bolt-replay-of-event-record-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: replay-loss-record-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: prerun-guard-test-lacks-event-replayer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: boardengine-integration-tests-lack-event-replayer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: replay-loss-filed-under-unrelated-entry
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: one-append-lines-lose-order
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-less-than-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings, none carried from earlier rounds.
The two MEDIUM design keys (`record-only-upsert-records-no-event`, `bolt-replay-of-event-record-untested`) gate the loop.
`replay-loss-filed-under-unrelated-entry` is marked design-wrong because its fix adds a replayer name across the fabric replay contract.
