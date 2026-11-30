---
round: 1
ledger:
  - key: area-start-over-live-hub
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: window-verb-path-swap
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: gate-run-memory-scope-in-area
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: area-off-while-processes-live
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: scope-verbs-reach-supervisor-and-attach
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: installed-lym-grant-across-deploy
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: stage1-land-row-deploy
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: host-side-input-write-grants
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: git-credential-server-environment
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pty-injection-bound-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: deploy-bound-on-branch-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: codex-binary-grant
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: decision-behaviours-without-criteria
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: p7-records-task-purpose
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-background-changes-in-notes
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: criteria-test-tiers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: area-deploy-before-push
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: host-side-git-rule-scope
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unpinned-tmux-bus-and-pidfd-facts
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The main themes are:

- Transitions between host and area: turning the area on over a live hub, and off while area processes live.
- Paths from inside the area to host code or processes: the `window` verb, `lym area deploy`, write grants on host inputs,
  and the supervisor's scope verbs.
- Behaviour that does not work inside the area: gate memory scopes, the installed `lym` after a deploy, the Land row's
  deploy, git credentials and the Codex binary.
- Record upkeep: missing criteria, test tiers, unpinned facts and PATTERN background changes held in Notes.

`p7-records-task-purpose` is a question for the run's parent.
