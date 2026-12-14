---
round: 3
ledger:
    - key: gitshim-verb-runs-root-stencil-seed
      rounds:
        - 1
      status: resolved
    - key: shim-own-git-reads-bypass-gitexec
      rounds:
        - 1
      status: resolved
    - key: reset-floor-not-reread-under-locks
      rounds:
        - 1
      status: resolved
    - key: stage-update-duplicates-unlisted-stage
      rounds:
        - 1
      status: resolved
    - key: real-git-resolution-replaces-wrapper-program
      rounds:
        - 1
      status: resolved
    - key: non-orchestrator-prime-strand-misses-git-prime-rule
      rounds:
        - 1
      status: resolved
    - key: shim-unlisted-git-global-options
      rounds:
        - 1
      status: resolved
    - key: gitrepo-public-methods-bundled-in-fabricengine-card
      rounds:
        - 1
      status: resolved
    - key: docs-overview-stale
      rounds:
        - 1
      status: resolved
    - key: daemon-stopreflogs-read-only-claim
      rounds:
        - 1
      status: resolved
    - key: rebase-way-forward-shadowed-by-head-rule
      rounds:
        - 1
      status: resolved
    - key: non-commit-target-named-input-unreachable
      rounds:
        - 1
      status: resolved
    - key: git-facts-open-host-git-before-caller-scope
      rounds:
        - 1
      status: resolved
    - key: real-git-shim-root-follows-caller-environment
      rounds:
        - 2
      status: resolved
    - key: shim-repo-lookup-fails-without-work-tree
      rounds:
        - 2
      status: resolved
    - key: reflog-mark-edits-moveownref-not-hostrunreason
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: own-branch-read-through-open-not-newtopology
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: shim-reset-commit-or-path-passes-ref-move
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 13 findings (2 BLOCKING, 6 MEDIUM, 5 LOW), all reported resolved in round 2.

Round 2 raised 2 BLOCKING design findings on how the shim finds and calls the real git, both reported resolved in round 3.

Round 3 raised 3 new BLOCKING findings.
Two are on card 4, which does not carry two entries added to the decision record on 2026-12-14: where the reflog mark is built, and how the own branch is read.
Both are local corrections that the finding text fixes.
The third is on cards 7 and 8: the shim's `reset` reading can pass a ref-moving call to the real git, because `IsCommit` ignores the call's `--git-dir` and a commit followed by a bare `--` counts as the path form.
Its fix changes the `IsCommit` interface and the rule for the path form, so it needs a fresh review.

No key recurs across rounds.
