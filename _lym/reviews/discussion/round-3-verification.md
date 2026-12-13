---
round: 3
entries:
  - key: gated-kinds-trust-tent-written-targets-and-any-caller
    status: closed
    finding: F1
    reason: "Uncommitted fix to decision-record.md D10: both kinds take the own branch from the slug and move it by plumbing with its old value, webster-reset admits only the Master strand (matches websterengine.MerriamStrandRole), the bound and PlanReset answer are stated, and the refusal rows are in the criteria"
  - key: host-git-confinement-denies-gated-kind-ref-writes
    status: closed
    finding: F4
    reason: "Uncommitted fix to D7 and D10: every ref move and commit object is made outside the confinement by commit-tree and update-ref, only index and worktree writes are confined, and the criteria require fast-forward, conclude, abort and webster-reset to succeed under the policy"
  - key: daemon-follows-symlinked-index-into-tent-readable-dir
    status: closed
    finding: F5
    reason: "Uncommitted fix to D7: index opened without following a symlink and only if regular, index.lock written through its own exclusive descriptor, stage directory in lym-host which grants.yaml does not grant, general no-follow rule and symlink-index criterion row added"
  - key: host-git-policy-directory-tent-replaceable
    status: closed
    finding: F6
    reason: "Uncommitted fix to D7 and D9: host-git config directory moved to a per-hub tenter-git directory under lym's read-only-granted state directory, approved under TENTER_CONFIG_DIR, and added to the start check's write probe and its criterion"
  - key: brokered-reset-leaves-merge-state
    status: open
    finding: F7
    reason: "D7 now removes the merge state and D6 refuses --soft, but D10's new plumbing merge --continue commits with parents own tip and record warp_source with no MERGE_HEAD condition; after reset --hard the checkout is clean, so JudgeRecordedMergeGone passes it and commit-tree, unlike git commit, would land HEAD's tree as a two-parent commit, the loss F7 describes and the new criterion row forbids"
  - key: mergetree-object-env-question-deferred
    status: closed
    finding: F8
    reason: "Uncommitted fix to D10: Unverified sentence replaced with the runCheckedEnv to gitexec.RunWithEnv answer, which matches the code, and a criterion pins that a tented MergeTree leaves the store's object files unchanged"
  - key: daemon-git-breaks-fabric-boundary
    status: closed
    finding: F9
    reason: "Uncommitted fix to D7, Scope and Constraints: stage, commit and reset are general fabricengine verbs on a pair's own branch with destructive primitives in destroy.go, and fabric gains no knowledge of creel"
  - key: shim-breaks-gitrepo-client-boundary
    status: closed
    finding: F10
    reason: "Uncommitted fix to PATTERN changes: a PATTERN-gitrepo-client-boundary changes bullet states the shim exception within the 280-character rule-text cap, with the Constraints bullet and the background-file review criterion covering it"
---
