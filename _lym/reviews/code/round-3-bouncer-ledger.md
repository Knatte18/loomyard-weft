---
round: 3
ledger:
  - key: control-char-in-stored-line-escapes-tenter
    rounds: [1]
    status: resolved
  - key: revival-filter-breaks-wrapped-line-before-unwrap
    rounds: [1]
    status: resolved
  - key: unconfined-strands-tented-after-revival
    rounds: [1, 2]
    status: resolved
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
    rounds: [2, 3]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---
Round 1 raised seven findings, and round 2 reported six of them resolved.

The seventh, on strands that run inside tenter only after a revival, was ruled on: every revived line stays inside tenter.
Its remainder was the change description, which round 3 reports as rewritten and matching the code.

Round 2 added a BLOCKING decision on the launch script that a tented process may be able to rewrite before the pane sources it.
Ruling `arbiter-r2-f23a98` accepts that gap for this task and keeps the code, on the condition that `_lym/landing/summary.md` states it under `## Design decisions` and leaves closing it to a later change.
Round 3 finds that statement missing, and this is its only finding.
Whether the tenter policy grants writes to the launch directory remains unverified.
