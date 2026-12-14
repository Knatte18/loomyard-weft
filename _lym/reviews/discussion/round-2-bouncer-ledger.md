---
round: 2
ledger:
    - key: run-agent-reaches-operator-actions
      rounds:
        - 1
      status: resolved
    - key: dev-mode-unbounded
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: reexec-idle-exit-vs-child-in-flight
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: auth-cookie-flow-unpinned
      rounds:
        - 1
      status: resolved
    - key: farm-switch-not-governing-placement
      rounds:
        - 1
      status: resolved
    - key: setting-write-paths-disagree
      rounds:
        - 1
      status: resolved
    - key: local-waiter-has-no-worktree
      rounds:
        - 1
      status: resolved
    - key: duplicate-hub-shortname
      rounds:
        - 1
      status: resolved
    - key: htmx-4xx-not-swapped
      rounds:
        - 1
      status: resolved
    - key: acceptance-tiers-and-pattern-test-unnamed
      rounds:
        - 1
      status: resolved
    - key: handed-hub-path-check-and-route
      rounds:
        - 1
      status: resolved
    - key: child-verbs-outside-runproc
      rounds:
        - 1
      status: resolved
    - key: dev-mode-layout-source-and-reexec
      rounds:
        - 1
      status: resolved
    - key: handed-hubs-lost-on-idle-exit
      rounds:
        - 1
      status: resolved
    - key: github-import-guard-criterion-vacuous
      rounds:
        - 1
      status: resolved
    - key: local-farm-dedupe-key
      rounds:
        - 1
      status: resolved
    - key: throttle-action-names-no-machine
      rounds:
        - 1
      status: resolved
    - key: a4-a6-links-before-runs-layout
      rounds:
        - 1
      status: resolved
    - key: open-risks-settled-lines
      rounds:
        - 1
      status: resolved
    - key: dev-mode-hub-path-outlives-dev-mode
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: hub-container-not-resolvable-as-worktree
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: account-windows-no-seam-reader
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
# Cross-round narrative

Round 1 opened 19 keys.
Round 2 closed 17 of them and left two open, then added three new keys.

- Dev mode: its POST refusal and its `/hubs` paths both reach past the end of dev mode (two BLOCKING keys).
- Hub and account reads: D3's prime resolve takes the wrong kind of path, a resolve that the round-1 fix for the handed-hub path brought in.
  The account windows have no reader that the provider seam allows (two BLOCKING keys).
- Server lifecycle: the re-exec hold and idle exit still miss some actions in flight, and the child bound has no value or expiry action (MEDIUM, carried from round 1).

The review did not read the lines of `primeOfHub` in `internal/machinecli/forget.go` from line 227 on.
It found no account-window reader outside `claudeengine`, and marks that as unverified.
