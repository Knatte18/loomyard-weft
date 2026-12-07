---
round: 1
ledger:
  - key: rescue-covers-diverged-side-only
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: rescue-push-without-teardown-lock
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: owner-machine-background-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: ledger-rescues-never-cleared
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failing-rescue-posts-no-alarm
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: beam-pairs-keep-sync-halt
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: non-pusher-checks-still-pause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: gate-exemption-passes-hibernate-pause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: target-refused-filter-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: rescue-run-tips-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pusher-hub-pause-exemption-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: rescue-ledger-write-failure-misreported
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: single-repo-rescue-ref-misnamed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: rescue-alarm-wrong-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-exemption-passes-bolt-hold
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: tenderengine-doc-names-hub-pause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The gating findings cluster in the new rescue path (which sides it covers, locking, alarms, the ledger's stored names, tests)
and in the pushers' exemption from pauses.
Three decision findings ask for a choice on beam pairs, the non-pusher checks and hibernate's hub pause.
