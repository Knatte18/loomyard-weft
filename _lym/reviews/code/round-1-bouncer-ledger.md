---
round: 1
ledger:
  - key: pusher-verb-check-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: level-settle-reason-clear-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: record-declined-decides-outside-lock
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: mark-owed-clears-check-stop-early
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: transient-failure-reads-as-not-retried
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: notice-claims-pause-not-made
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: run-silent-exit-paths
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: resume-docs-old-spawn-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: amend-deny-misses-git-dash-c
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: skip-docs-stale-for-pusher-check
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: check-stop-reason-repeats-wrapper
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
Its gating findings are two test gaps: the pusher verb's choice of pre-push check, and the level settle's clearing of the push ledger's reason fields.
The rest concern the ledger reason's lifecycle in `runpusher`, the pre-push notice, the amend deny, and stale text in docs and the change description.
