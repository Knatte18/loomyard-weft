---
round: 1
ledger:
  - key: d1-post-reply-criterion-bridge-stand-in
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: stale-meeting-record-unbounded-gate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-peer-list-shows-no-link-state
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-unsettled-with-link-up-no-way-forward
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d2-no-link-way-forward-step-already-taken
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d5-wording-list-misses-help-and-comments
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: slack-geometry-constraint-inexact
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every entry is new and open.

The gating entries fall in three areas:

- The test for the post and reply gate: the criterion as written asks for a stand-in of another module's bridge.
- The meeting record the gate reads: nothing bounds how long a record left by a dead peer service stays linked.
- The way forward for an unsettled message: the check it names shows no link state, and it has no step for a cause on the receiving side.

The D2 wording entry depends on which link check D4 settles on.
