---
round: 2
ledger:
  - key: pusher-wait-never-ends-on-real-clock
    rounds: [1]
    status: resolved
  - key: round-files-outside-lym
    rounds: [1]
    status: resolved
  - key: request-written-before-pause-gate
    rounds: [1]
    status: resolved
  - key: last-attempt-stamped-after-push
    rounds: [1]
    status: resolved
  - key: unresolvable-source-fails-whole-round
    rounds: [1]
    status: resolved
  - key: teardown-tag-and-delete-pushes-outside-round
    rounds: [1]
    status: resolved
  - key: multi-ref-failure-branches-untested
    rounds: [1]
    status: resolved
  - key: dropped-own-request-loops-holder
    rounds: [1]
    status: resolved
  - key: pair-remote-weft-push-goes-alone-wording
    rounds: [1]
    status: resolved
  - key: daemon-wakeups-pusher-wait-entry-stale
    rounds: [1]
    status: resolved
---

Round 1 raised ten findings, two of them BLOCKING.
Round 2's review resolves all ten and raises none, so nothing is open.
