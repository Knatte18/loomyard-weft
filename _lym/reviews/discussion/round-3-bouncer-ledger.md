---
round: 3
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
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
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
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: host-git-confinement-denies-gated-kind-ref-writes
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: daemon-follows-symlinked-index-into-tent-readable-dir
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: host-git-policy-directory-tent-replaceable
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: brokered-reset-leaves-merge-state
      rounds:
        - 3
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: mergetree-object-env-question-deferred
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: daemon-git-breaks-fabric-boundary
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: shim-breaks-gitrepo-client-boundary
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened 17 findings.
Round 2 closed 11 of them and added one key.
Round 3 closed four more keys, kept three themes open in narrower form, and opened seven keys.

Mapping of round-3 findings to keys: F1 `gated-kinds-trust-...`, F2 `webster-reset-writes-...`, F3 `host-operations-symlink-swap-...`, F4 to F10 the seven new keys in order.

The open themes are these:

- **Gated runs on the host:** the branch they move follows a HEAD the tent writes, `webster-reset` admits any caller, and the host confinement does not let them update refs.
- **Host execution over tent-controlled paths:** the daemon follows a symlinked index, the policy directory is tent-writable, and the policy lacks `env` and `network` sections.
- **Reset behaviour:** a brokered reset leaves the merge state files in place.
- **In-tent code-store writers:** merge-verb routing, the `lym fabric commit` classification and the writer search.
- **Repository rules:** the daemon's git against the fabric boundary, and the shim against the git client boundary.
- **Deferred fact:** whether `gitrepo` can pass object-directory variables to one git call.
