---
round: 2
ledger:
  - key: pusher-verb-check-wiring-untested
    rounds: [1]
    status: resolved
  - key: level-settle-reason-clear-untested
    rounds: [1]
    status: resolved
  - key: merge-danger-door-two-way
    rounds: [1]
    status: resolved
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: resolved
  - key: record-declined-decides-outside-lock
    rounds: [1]
    status: resolved
  - key: mark-owed-clears-check-stop-early
    rounds: [1]
    status: resolved
  - key: transient-failure-reads-as-not-retried
    rounds: [1]
    status: resolved
  - key: notice-claims-pause-not-made
    rounds: [1]
    status: resolved
  - key: run-silent-exit-paths
    rounds: [1]
    status: resolved
  - key: resume-docs-old-spawn-reason
    rounds: [1]
    status: resolved
  - key: amend-deny-misses-git-dash-c
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: skip-docs-stale-for-pusher-check
    rounds: [1]
    status: resolved
  - key: check-stop-reason-repeats-wrapper
    rounds: [1]
    status: resolved
---

Round 1 found two test gaps in the pusher, defects in how `runpusher` records its ledger reason,
and faults in the pre-push notice, the amend deny, the docs and the change description.
Round 2 found all of these resolved except the amend deny,
which still passes a quoted or set-apart global-flag value, at LOW.
The loop converged in round 2.
