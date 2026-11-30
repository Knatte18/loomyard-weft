---
round: 3
ledger:
    - key: launcher-environment-inherits-host-secrets
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: exited-sender-in-removed-scope-tests-as-host
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: area-stop-order-bypasses-runproc
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: area-start-over-live-hub
      rounds:
        - 1
        - 2
      status: resolved
    - key: server-environment-inherits-host-secrets
      rounds:
        - 2
      status: resolved
    - key: host-side-input-write-grants
      rounds:
        - 1
        - 2
      status: resolved
    - key: pty-injection-bound-unpinned
      rounds:
        - 1
        - 2
      status: resolved
    - key: unpinned-tmux-bus-and-pidfd-facts
      rounds:
        - 1
        - 2
      status: resolved
    - key: window-verb-path-swap
      rounds:
        - 1
      status: resolved
    - key: gate-run-memory-scope-in-area
      rounds:
        - 1
      status: resolved
    - key: area-off-while-processes-live
      rounds:
        - 1
      status: resolved
    - key: scope-verbs-reach-supervisor-and-attach
      rounds:
        - 1
      status: resolved
    - key: installed-lym-grant-across-deploy
      rounds:
        - 1
      status: resolved
    - key: stage1-land-row-deploy
      rounds:
        - 1
      status: resolved
    - key: git-credential-server-environment
      rounds:
        - 1
      status: resolved
    - key: deploy-bound-on-branch-check
      rounds:
        - 1
      status: resolved
    - key: codex-binary-grant
      rounds:
        - 1
      status: resolved
    - key: decision-behaviours-without-criteria
      rounds:
        - 1
      status: resolved
    - key: p7-records-task-purpose
      rounds:
        - 1
      status: resolved
    - key: pattern-background-changes-in-notes
      rounds:
        - 1
      status: resolved
    - key: criteria-test-tiers
      rounds:
        - 1
      status: resolved
    - key: area-deploy-before-push
      rounds:
        - 1
      status: resolved
    - key: host-side-git-rule-scope
      rounds:
        - 1
      status: resolved
---
Round 1 raised problems with the transitions between host and area, paths from inside the area to host code,
behaviour that fails inside the area, and record upkeep.
Round 2 resolved most of them and added a finding on the server environment.
Round 3 confirms the five round-2 findings resolved.

Round 3 opens three new BLOCKING design findings on lines the last fixes changed:

- `launcher-environment-inherits-host-secrets`: only the tmux server's environment is filtered,
  so the launcher and the processes it starts hold the host shell's variables where a pane can read them.
- `exited-sender-in-removed-scope-tests-as-host`: an unreaped sender whose scope is removed fails the scope match
  and is accepted as a host process.
- `area-stop-order-bypasses-runproc`: `lym area stop` states two orders,
  and one ends run processes by scope stop against `PATTERN-child-processes`.
