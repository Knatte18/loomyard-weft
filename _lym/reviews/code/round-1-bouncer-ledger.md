---
round: 1
ledger:
  - key: stalled-hosted-pusher-not-recovered
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-and-blast-radius
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hosted-pusher-path-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: push-round-window-dobby-wide
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: hosted-panic-leaves-lock-held
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hosted-pushers-stop-after-binary-swap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: runpusher-doc-spawn-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: boardengine-doc-spawn-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pusher-help-rescue-alarm-line-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: run-pusher-in-process-doc-pause-hold
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with ten findings: three MEDIUM and seven LOW, none BLOCKING.
The review says the diff does what the amended Goal asks.
The open points concern hosting the pushers inside the dobby: recovery from a stall, the reach of the push round window, behaviour after a panic or a binary swap, test coverage, and docs that still describe the pusher as spawn-only.
No gating finding is present.
