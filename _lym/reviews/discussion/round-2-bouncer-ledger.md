---
round: 2
ledger:
    - key: area-start-over-live-hub
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: server-environment-inherits-host-secrets
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: host-side-input-write-grants
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: pty-injection-bound-unpinned
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unpinned-tmux-bus-and-pidfd-facts
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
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
Round 2 resolved most of them.

Still open:

- `area-start-over-live-hub`: the host-process identity test misses processes on a binary replaced by rename,
  and the reed watchdog.
- `server-environment-inherits-host-secrets`: new in round 2; the server environment is built from a deny list.
- `host-side-input-write-grants`: other hubs' roots are no host-side input, and a `write` row states no bound.
- `pty-injection-bound-unpinned` and `unpinned-tmux-bus-and-pidfd-facts`: kernel facts still cited to unread source.

`p7-records-task-purpose` is resolved by an added decision-record entry,
which also orders a replacement of one `## Open risks` bullet;
the record still held the old bullet at review time.
