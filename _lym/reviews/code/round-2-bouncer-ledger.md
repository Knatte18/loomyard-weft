---
round: 2
ledger:
  - key: gatefixer-tests-stand-in-runner-and-record
    rounds: [1]
    status: resolved
  - key: webster-fixers-never-reach-usage-limit-hold
    rounds: [1]
    status: resolved
  - key: wait-begun-with-turn-start-in-same-read-never-ends
    rounds: [1]
    status: resolved
  - key: failed-record-write-splits-memory-and-disk-waits
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: newest-turn-end-session-signal-branch-untested
    rounds: [1]
    status: resolved
  - key: load-path-wait-lacks-deadline-stop-turn-start-rows
    rounds: [1]
    status: resolved
  - key: hold-error-after-sent-resend-ends-fixer
    rounds: [1]
    status: resolved
  - key: unended-wait-counts-only-to-reset
    rounds: [1]
    status: resolved
  - key: shuttleengine-new-branches-without-rows
    rounds: [1]
    status: resolved
  - key: tackler-reentry-pause-extension-untested
    rounds: [1]
    status: resolved
  - key: account-switcher-doc-says-engine-without-it-waits
    rounds: [1]
    status: resolved
  - key: daemon-wakeups-list-misdescribes-load-hold-wake
    rounds: [1]
    status: resolved
  - key: blast-radius-names-less-than-diff-breaks
    rounds: [1]
    status: resolved
  - key: shuttlefake-usage-limit-engines-stand-in-for-claudeengine
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

Round 1's thirteen keys are carried.
Twelve are resolved: the gatefixer stand-ins were replaced by the real runner, the webster fixers reach the hold, and the remaining test, doc and blast-radius findings were fixed or withdrawn.
One stays open: a failed record write splits the in-memory wait from the record (F4, now F15).
The fix covers a failed write while the wait runs, but a failed begin write still loses the wait when it ends, so the run's deadline moves back.
Round 2 adds one BLOCKING key (F14): the new `shuttlefake` usage-limit engines stand in for `claudeengine`, a choice between accepting the gap with a departure trailer and a sweep-doc row or building the corpus recording.
