---
round: 1
ledger:
  - key: pusher-wait-never-ends-on-real-clock
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: round-files-outside-lym
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: request-written-before-pause-gate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: last-attempt-stamped-after-push
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unresolvable-source-fails-whole-round
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: teardown-tag-and-delete-pushes-outside-round
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: multi-ref-failure-branches-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dropped-own-request-loops-holder
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pair-remote-weft-push-goes-alone-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: daemon-wakeups-pusher-wait-entry-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first review; no earlier ledger exists.
Ten findings are open.
The two BLOCKING ones are the pusher's interval wait never ending on a real clock and the round's queue files sitting in the git dir outside `.lym`.
The MEDIUM design ones cover pause-gate ordering, `LastAttempt` stamping, one unresolvable source failing a whole round, and missing multi-ref failure tests.
The MEDIUM scope one is the teardown's tag push and remote deletes staying outside the round.
Two LOW consistency findings concern `PATTERN-pair-remote` and `PATTERN-daemon-wakeups` wording.
