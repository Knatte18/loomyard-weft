---
round: 1
ledger:
  - key: paused-restore-single-shot
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: viewer-left-on-closing-paused-window
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: paused-window-not-selected-on-booted-session
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dobby-logs-restore-that-did-not-happen
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: operator-claude-sessions-lack-scribe-switch
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: summary-omits-unrun-changed-tests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-keep-viewer-never-moves-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pause-hold-comments-describe-one-line
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: overview-omits-held-verb-and-restore-trigger
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: nine findings, one MEDIUM, six LOW, two NIT; none BLOCKING. The review found all three goal points built and nothing unrequested.

The one gating item is the paused-run restore in `internal/dobbyengine/pausedruns.go`: it is attempted on a single tick, held in memory, so three kinds of run lose their window.

Two LOW items concern which tmux window a viewer sees around the paused window. One LOW item is an open choice about the operator's own Claude sessions, which the review defers to the run's parent. The rest are log, wording, documentation and change-description corrections.
