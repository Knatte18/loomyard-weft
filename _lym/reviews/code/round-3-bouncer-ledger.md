---
round: 3
ledger:
    - key: gatefixer-tests-stand-in-runner-and-record
      rounds:
        - 1
      status: resolved
    - key: webster-fixers-never-reach-usage-limit-hold
      rounds:
        - 1
      status: resolved
    - key: wait-begun-with-turn-start-in-same-read-never-ends
      rounds:
        - 1
      status: resolved
    - key: failed-record-write-splits-memory-and-disk-waits
      rounds:
        - 1
        - 2
        - 3
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: newest-turn-end-session-signal-branch-untested
      rounds:
        - 1
      status: resolved
    - key: load-path-wait-lacks-deadline-stop-turn-start-rows
      rounds:
        - 1
      status: resolved
    - key: hold-error-after-sent-resend-ends-fixer
      rounds:
        - 1
      status: resolved
    - key: unended-wait-counts-only-to-reset
      rounds:
        - 1
      status: resolved
    - key: shuttleengine-new-branches-without-rows
      rounds:
        - 1
      status: resolved
    - key: tackler-reentry-pause-extension-untested
      rounds:
        - 1
      status: resolved
    - key: account-switcher-doc-says-engine-without-it-waits
      rounds:
        - 1
      status: resolved
    - key: daemon-wakeups-list-misdescribes-load-hold-wake
      rounds:
        - 1
      status: resolved
    - key: blast-radius-names-less-than-diff-breaks
      rounds:
        - 1
      status: resolved
    - key: shuttlefake-usage-limit-engines-stand-in-for-claudeengine
      rounds:
        - 2
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1's thirteen keys were carried; twelve are resolved and one, the failed record write, stays open.
Round 3 narrows that key: both send-path rows now pin a failed write, but a later successful write through `updateRelaunchRecord` replaces `run.state` and drops the wait kept only in memory (F17).
The fix is local: keep the unrecorded ended waits on the Run itself and fold them into the next good write.
The stand-in key from round 2 (F14, now F16) is unchanged and widened to the in-package fakes in `usagelimitwait_test.go`.
It needs a choice between a `Pattern-Departure: PATTERN-test-stand-ins` trailer with inventory rows, and a real `claudeengine` corpus recording.
