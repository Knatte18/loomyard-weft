---
round: 2
ledger:
  - key: control-char-in-stored-line-escapes-tenter
    rounds: [1]
    status: resolved
  - key: revival-filter-breaks-wrapped-line-before-unwrap
    rounds: [1]
    status: resolved
  - key: unconfined-strands-tented-after-revival
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: no-op-line-still-needs-tenter-start
    rounds: [1]
    status: resolved
  - key: revival-wrap-wiring-untested
    rounds: [1]
    status: resolved
  - key: revive-filter-field-comment-stale
    rounds: [1]
    status: resolved
  - key: sole-parsers-bullet-comma-splice
    rounds: [1]
    status: resolved
  - key: revived-line-runs-from-session-writable-launch-script
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---
Round 1 raised seven findings.
Round 2 reports six of them resolved, including the control-character escape and the filter that broke the wrapped line's quoting.

The question of strands that run inside tenter only after a revival was ruled on: every revived line stays inside tenter.
What remains under that key is the change description in `_lym/landing/summary.md`, which the review says was not rewritten as ruled and holds other claims the round-1 fix made false.

Round 2 adds one BLOCKING decision: the rebuilt wrap reaches the pane through a launch script under the anchor's `.lym`, which a tented process may be able to rewrite before the pane sources it.
The review leaves to the run's parent whether to accept that gap or close it in this task.
It marks as unverified whether the tenter policy grants writes to that directory.

The review also notes that the wiring in `reedcli`, `areacli` and `battencli` is still untested.
