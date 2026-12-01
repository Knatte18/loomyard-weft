---
round: 1
ledger:
  - key: gatefixer-tests-stand-in-runner-and-record
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: webster-fixers-never-reach-usage-limit-hold
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: wait-begun-with-turn-start-in-same-read-never-ends
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-record-write-splits-memory-and-disk-waits
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: newest-turn-end-session-signal-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: load-path-wait-lacks-deadline-stop-turn-start-rows
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: hold-error-after-sent-resend-ends-fixer
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unended-wait-counts-only-to-reset
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shuttleengine-new-branches-without-rows
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tackler-reentry-pause-extension-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: account-switcher-doc-says-engine-without-it-waits
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: daemon-wakeups-list-misdescribes-load-hold-wake
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-less-than-diff-breaks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised thirteen findings, all open; no earlier ledger exists.
The BLOCKING one is the gatefixer tests' hand-written run record and scripted runner.
The MEDIUM design findings are the webster fixers missing the hold, a wait begun beside a turn start, a failed record write splitting memory from disk, and two untested paths.
The rest are LOW test gaps, doc and pattern wording, and the blast radius.
