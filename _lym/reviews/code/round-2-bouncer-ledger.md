---
round: 2
ledger:
  - key: rescue-covers-diverged-side-only
    rounds: [1]
    status: resolved
  - key: rescue-push-without-teardown-lock
    rounds: [1]
    status: resolved
  - key: owner-machine-background-stale
    rounds: [1]
    status: resolved
  - key: ledger-rescues-never-cleared
    rounds: [1]
    status: resolved
  - key: failing-rescue-posts-no-alarm
    rounds: [1]
    status: resolved
  - key: beam-pairs-keep-sync-halt
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: non-pusher-checks-still-pause
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gate-exemption-passes-hibernate-pause
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: target-refused-filter-untested
    rounds: [1]
    status: resolved
  - key: rescue-run-tips-untested
    rounds: [1]
    status: resolved
  - key: pusher-hub-pause-exemption-untested
    rounds: [1]
    status: resolved
  - key: rescue-ledger-write-failure-misreported
    rounds: [1]
    status: resolved
  - key: single-repo-rescue-ref-misnamed
    rounds: [1]
    status: resolved
  - key: rescue-alarm-wrong-way-forward
    rounds: [1]
    status: resolved
  - key: gate-exemption-passes-bolt-hold
    rounds: [1]
    status: resolved
  - key: tenderengine-doc-names-hub-pause
    rounds: [1]
    status: resolved
---

Round 1's findings on the rescue path, its tests and its docs are resolved.
Three remain, each with a ruling the code or wording at HEAD does not yet carry:
beam pairs still hold their pusher on a refusal, non-pusher checks still pause the run,
and the hibernate trade-off of the pause-gate exemption is not named.
