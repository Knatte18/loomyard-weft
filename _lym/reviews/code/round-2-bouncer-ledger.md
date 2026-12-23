---
round: 2
ledger:
  - key: paused-restore-single-shot
    rounds: [1]
    status: resolved
  - key: viewer-left-on-closing-paused-window
    rounds: [1]
    status: resolved
  - key: paused-window-not-selected-on-booted-session
    rounds: [1]
    status: resolved
  - key: dobby-logs-restore-that-did-not-happen
    rounds: [1]
    status: resolved
  - key: operator-claude-sessions-lack-scribe-switch
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-omits-unrun-changed-tests
    rounds: [1]
    status: resolved
  - key: stale-keep-viewer-never-moves-wording
    rounds: [1]
    status: resolved
  - key: pause-hold-comments-describe-one-line
    rounds: [1]
    status: resolved
  - key: overview-omits-held-verb-and-restore-trigger
    rounds: [1]
    status: resolved
---

Round 1: nine findings, one MEDIUM, six LOW, two NIT; none BLOCKING.
The one gating item was the single-shot restore of a paused run.

Round 2: eight of the nine are resolved, the gating one included, and no new finding was raised.

The one item still open is the operator's own Claude sessions and the scribe reminder.
The run's parent ruled that the code stays as it is and that only the scribe section of `_lym/landing/summary.md` is corrected.
That correction had not been made in round 2, so the item changed from an open choice to a description that disagrees with the code.
