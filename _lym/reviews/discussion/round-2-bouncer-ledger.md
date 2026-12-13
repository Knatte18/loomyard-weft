---
round: 2
ledger:
    - key: tented-merge-task-cannot-merge
      rounds:
        - 1
      status: resolved
    - key: webster-reset-writes-code-store-from-tent
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: commit-hook-environment-refuses-own-git-add
      rounds:
        - 1
      status: resolved
    - key: host-staging-enters-nested-repository
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: symlinked-stage-directory-escapes-worktree
      rounds:
        - 1
      status: resolved
    - key: commit-all-switch-not-carried-end-to-end
      rounds:
        - 1
      status: resolved
    - key: commit-message-hooks-and-message-file
      rounds:
        - 1
      status: resolved
    - key: pushed-floor-moves-before-reset-swap
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: resolver-shim-directory-recognition-unstated
      rounds:
        - 1
      status: resolved
    - key: host-operations-symlink-swap-unbounded
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: latency-figure-unmeasurable-and-reach-unproven
      rounds:
        - 1
      status: resolved
    - key: code-store-variable-and-own-branch-source-unresearched
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: reset-without-commit-on-detached-head-undefined
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: path-form-reset-needlessly-brokered
      rounds:
        - 1
      status: resolved
    - key: global-location-options-and-alias-config-read
      rounds:
        - 1
      status: resolved
    - key: stale-reflog-lines-and-stale-shim-script
      rounds:
        - 1
      status: resolved
    - key: broker-timeout-message-disagrees-with-client
      rounds:
        - 1
      status: resolved
    - key: gated-kinds-trust-tent-written-targets-and-any-caller
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened 17 findings.
Round 2 closed 11 of them, kept 6 open and added one new key.

The open themes are these:

- **Gated runs on the host:** the `fabric-merge` and `webster-reset` kinds act on values the tent can write, and `fabric-merge` states no requester bound.
  This is the new key, raised against the routes added for the round-1 merge and reset gaps.
- **In-tent code-store writers:** the list still rests on an import search, not a search of write entry points, and the reset handoff's place relative to the webster lock is unstated.
- **Host execution over tent-controlled input:** the nested-repository filter behaviour is unpinned, the floor re-read is not ordered against a push in transfer, and the host confinement has no defined policy and an index-copy grant that fails the stage.
- **Smaller contracts:** the shim's source for the worktree root, and host reset behaviour by mode and on a detached HEAD.
