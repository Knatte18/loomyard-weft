---
round: 1
ledger:
    - key: tented-merge-stale-head-reverts-own-commits
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: linked-records-git-files-written-through-by-host
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: removal-outside-destroy-go-unguarded
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: host-git-executors-skip-destruction-gate
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: fabriccli-imports-shuttle-and-strandbroker
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: fabric-parses-git-head-and-merge-head
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: host-conclude-record-not-carried-by-action
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: test-support-copied-across-packages
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: hand-written-transcript-and-report-stand-ins
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: failed-worktree-reset-after-branch-swap
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: failed-swap-without-push-names-no-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tented-landing-chain-loses-merged-tree
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tented-merge-continue-drops-unresolved-paths
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: gitrepo-boundary-background-push-lock-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: host-reset-reads-origin-under-push-skip
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: merge-state-file-names-repeated-literals
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
# Cross-round narrative

Round 1 is the first round: 16 findings (9 BLOCKING, 5 MEDIUM, 1 LOW, 1 NIT), all open.

- **Host-run safety:** a stale HEAD in a tented merge-in, host git writing through links, and a branch swap that is left half done or reported with no way forward.
- **Repository rules:** the destruction chokepoint (two keys), fabric isolation, git-format parsing, the action-carries-inputs rule, test isolation and test stand-ins.
- **Behaviour changed against the in-process path:** the landing chain's merged tree, the unresolved path list and the push skip.
- **Text:** one stale pattern background and repeated file-name literals.

The destruction-gate key is a decision for the run's parent: gate the executors, or declare a `PATTERN-fabric-boundary` change.

The review rejected one candidate, that `lymbin`'s tenter approval exceeds the kit's `os/exec` exemption.
