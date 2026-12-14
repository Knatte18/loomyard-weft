---
round: 2
ledger:
  - key: tented-merge-stale-head-reverts-own-commits
    rounds: [1]
    status: resolved
  - key: linked-records-git-files-written-through-by-host
    rounds: [1]
    status: resolved
  - key: removal-outside-destroy-go-unguarded
    rounds: [1]
    status: resolved
  - key: host-git-executors-skip-destruction-gate
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: fabriccli-imports-shuttle-and-strandbroker
    rounds: [1]
    status: resolved
  - key: fabric-parses-git-head-and-merge-head
    rounds: [1]
    status: resolved
  - key: host-conclude-record-not-carried-by-action
    rounds: [1]
    status: resolved
  - key: test-support-copied-across-packages
    rounds: [1]
    status: resolved
  - key: hand-written-transcript-and-report-stand-ins
    rounds: [1]
    status: resolved
  - key: failed-worktree-reset-after-branch-swap
    rounds: [1]
    status: resolved
  - key: failed-swap-without-push-names-no-way-forward
    rounds: [1]
    status: resolved
  - key: tented-landing-chain-loses-merged-tree
    rounds: [1]
    status: resolved
  - key: tented-merge-continue-drops-unresolved-paths
    rounds: [1]
    status: resolved
  - key: gitrepo-boundary-background-push-lock-stale
    rounds: [1]
    status: resolved
  - key: host-reset-reads-origin-under-push-skip
    rounds: [1]
    status: resolved
  - key: merge-state-file-names-repeated-literals
    rounds: [1]
    status: resolved
---
# Cross-round narrative

Round 1 raised 16 findings (9 BLOCKING, 5 MEDIUM, 1 LOW, 1 NIT), on host-run safety, repository rules, behaviour changed against the in-process path, and text.

Round 2 reports the fixes hold, with no new BLOCKING defect on the changed hunks. It has one finding, the open remainder of the destruction-gate key. Ruling `arbiter-r1-b52338` keeps the listed executors outside the `pathRequest` gate on condition that each doc comment states the guard it meets. Three comments in `internal/fabricengine/destroy.go` do not yet. The review gives the replacement lines, one for one, and asks for no pattern file change.
