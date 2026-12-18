---
round: 2
ledger:
  - key: d1-post-reply-criterion-bridge-stand-in
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: stale-meeting-record-unbounded-gate
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d4-peer-list-shows-no-link-state
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-unsettled-with-link-up-no-way-forward
    rounds: [1]
    status: resolved
  - key: d2-no-link-way-forward-step-already-taken
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d5-wording-list-misses-help-and-comments
    rounds: [1]
    status: resolved
  - key: slack-geometry-constraint-inexact
    rounds: [1]
    status: resolved
---

Round 2 narrowed the open set from seven keys to four.

- **Resolved:** the way forward for an unsettled message, the D5 wording list and the Slack geometry constraint.
- **d1-post-reply-criterion-bridge-stand-in:** the BLOCKING stand-in is gone. The row now drives the real bridge, but it still passes for a gate that ignores the machine, and the reply half has no refused case. It is now MEDIUM.
- **d4-peer-list-shows-no-link-state:** `lym peer list` now shows the link, but `lym peer join` does not reliably show liveness, and the dropped-link case has no next step. It is MEDIUM.
- **stale-meeting-record-unbounded-gate:** the bound is stated, but its reason is inexact and it leaves out the revoke case. It is LOW.
- **d2-no-link-way-forward-step-already-taken:** some steps are already taken, or are denied to the orch. It is LOW.
