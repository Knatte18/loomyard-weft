---
round: 1
ledger:
  - key: end-relaunch-trusts-tent-written-pane-id
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: start-spec-run-flags-unbounded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: identity-record-directory-unguarded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: identity-record-no-key-or-freshness
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: brokered-launch-untented-without-tenter
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: code-run-canary-resolved-inside-tent
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: canaries-miss-routes-to-reed-socket
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: gated-run-not-expressible-in-request
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: run-wide-end-contradicts-task-scope
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: canary-probe-tool-facts-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: attach-entry-points-undecided
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: in-tent-creel-daemon-takes-socket
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: acceptance-misses-relaunch-refusal-join
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: prompt-transport-and-runner-writes-unstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: orch-scope-reads-tent-writable-origin
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: old-binary-daemon-window
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: switch-off-overstated-for-marked-sessions
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened 17 findings, none carried from an earlier round.
The main thread is that the broker and the launch check rely on inputs or guards a tented session can influence: reed state, the start request, the identity record, the tmux and creel socket directories, and the origin record.
A second thread is existing paths the design does not yet serve: in-tent code-run confinement, gated runs and the attach entry points.
