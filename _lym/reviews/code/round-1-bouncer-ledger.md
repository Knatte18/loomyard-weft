---
round: 1
ledger:
  - key: handover-doc-overstates-backoffsleep-reach
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: failed-push-notice-via-runpush-notifier-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: backoff-sleep-and-takeover-notifier-seams-unobserved
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, all new, with nothing BLOCKING.
The gating one is the missing test for a failed push's notice through `RunPush.Notifier`.
The others are a doc comment on `HandOverOwnedElsewhere` that claims more reach for `BackoffSleep` than it has,
backoff-sleep and takeover-pass notifier seams that no row observes,
and a `## Merge danger` blast radius that names only `pairteardown`.
Each is a local correction to a comment, a test or the change description.
