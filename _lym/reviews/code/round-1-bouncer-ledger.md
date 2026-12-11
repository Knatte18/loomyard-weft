---
round: 1
ledger:
  - key: farm-refusal-way-forward-starts-no-farm
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: fabric-detached-push-starts-in-tent
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: background-farm-start-refuses-when-not-due
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tented-pusher-skip-silent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: spawn-tests-keep-tent-mark
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-daemon-starts-unconditional
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings: three MEDIUM and four LOW, none BLOCKING.
The gating one is the farm listener and farm start refusal, which names `lym beam start` although that starts neither.
The other MEDIUMs are the fabric commit's pusher still starting inside a tent and a blast radius line narrower than the diff.
The spawn enumeration beyond the five changed spawns, the fabric push and the tmux server is still unsettled.
The review rejected the claim that the tent mark reaches unconfined panes through a tmux server.
