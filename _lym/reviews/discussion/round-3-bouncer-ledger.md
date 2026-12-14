---
round: 3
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
    - key: reexec-idle-exit-vs-child-in-flight
      rounds:
        - 1
        - 2
        - 3
      status: open
      class: design
      severity: LOW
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
    - key: hub-container-not-resolvable-as-worktree
      rounds:
        - 2
      status: resolved
    - key: account-windows-no-seam-reader
      rounds:
        - 2
      status: resolved
    - key: dev-mode-tab-frames-successor-server
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
# Cross-round narrative

Round 1 opened 19 keys.
Round 2 closed 17 of them, left two open and added three new keys.
Round 3 closed the three new keys and `dev-mode-unbounded`, and added one.

- Dev mode: the response policy states no `frame-ancestors`, so a script left in an old dev-mode tab can frame the replacing server and borrow the operator's click (BLOCKING, new).
- Server lifecycle: the anchor move waits only on the hub owner's action records, not on the beam owners it also ends, and a hung autonomy-setter child has no end action (LOW, carried since round 1).

The review also noted two points it did not raise as findings: a child's refusal shown after the re-exec has no place in the listed state file, and no decision keeps an open form or its typed text across the five-second panel refresh.
