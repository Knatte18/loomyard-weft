---
round: 4
ledger:
    - key: tented-merge-task-cannot-merge
      rounds:
        - 1
      status: resolved
    - key: webster-reset-writes-code-store-from-tent
      rounds:
        - 1
        - 2
        - 3
      status: resolved
    - key: commit-hook-environment-refuses-own-git-add
      rounds:
        - 1
      status: resolved
    - key: host-staging-enters-nested-repository
      rounds:
        - 1
        - 2
      status: resolved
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
      status: resolved
    - key: resolver-shim-directory-recognition-unstated
      rounds:
        - 1
      status: resolved
    - key: host-operations-symlink-swap-unbounded
      rounds:
        - 1
        - 2
        - 3
      status: resolved
    - key: latency-figure-unmeasurable-and-reach-unproven
      rounds:
        - 1
      status: resolved
    - key: code-store-variable-and-own-branch-source-unresearched
      rounds:
        - 1
        - 2
      status: resolved
    - key: reset-without-commit-on-detached-head-undefined
      rounds:
        - 1
        - 2
      status: resolved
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
        - 3
      status: resolved
    - key: host-git-confinement-denies-gated-kind-ref-writes
      rounds:
        - 3
      status: resolved
    - key: daemon-follows-symlinked-index-into-tent-readable-dir
      rounds:
        - 3
      status: resolved
    - key: host-git-policy-directory-tent-replaceable
      rounds:
        - 3
      status: resolved
    - key: brokered-reset-leaves-merge-state
      rounds:
        - 3
      status: resolved
    - key: mergetree-object-env-question-deferred
      rounds:
        - 3
      status: resolved
    - key: daemon-git-breaks-fabric-boundary
      rounds:
        - 3
      status: resolved
    - key: shim-breaks-gitrepo-client-boundary
      rounds:
        - 3
      status: resolved
    - key: gated-merge-verbs-drop-fabric-rules
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tented-webster-reset-pushes-to-origin
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: host-git-policy-writes-agent-protected-files
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: unconfined-ref-update-follows-planted-reflog-symlink
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: host-private-dir-departs-from-lym-files
      rounds:
        - 4
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened 17 findings.
Round 2 closed 11 of them and added one key.
Round 3 closed four more keys, kept three themes open in narrower form, and opened seven keys.
Round 4 reports all ten round-3 findings resolved and opens five keys, all BLOCKING.

Mapping of round-4 findings to keys, in order: F11 `gated-merge-verbs-...`, F12 `tented-webster-reset-pushes-...`, F13 `host-git-policy-writes-...`, F14 `unconfined-ref-update-...`, F15 `host-private-dir-...`.

The new findings sit on the D7 and D10 text written to answer round 3:

- **Merge verbs:** describing them as plumbing lost fabric's own rules and refusals.
  Its harm after a tented `reset --hard` matches the one keyed `brokered-reset-leaves-merge-state`; a recurrence reopens that harm.
- **`webster-reset`:** the host pushes to origin on a tent's request, with no refusal for commits only origin holds.
- **Host execution:** the host-git policy can write files the agent policy pins, and an unconfined ref update can follow a reflog symlink.
- **Repository rules:** the place of the host-private directory against `PATTERN-lym-files`.
