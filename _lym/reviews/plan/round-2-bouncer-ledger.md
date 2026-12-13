---
round: 2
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
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: shim-repo-lookup-fails-without-work-tree
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 13 findings (2 BLOCKING, 6 MEDIUM, 5 LOW).
The round 2 review reports all of them resolved.

Round 2 raised 2 new findings, both BLOCKING and class `design`, both in how the shim finds and calls the real git.
First, `RealGit` recognises a shim directory only through a root computed from the caller's environment, so a moved or missing `HOME` or `XDG_STATE_HOME` can make the shim resolve itself.
Second, the shim's repository lookup needs a work tree, so calls in a bare repository or inside a `.git` directory fail instead of passing through.
Both fixes change how a part of the design works and need a fresh review.

No key recurs across rounds.
