---
round: 4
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
    - key: own-branch-read-through-open-not-newtopology
      rounds:
        - 3
      status: resolved
    - key: shim-reset-commit-or-path-passes-ref-move
      rounds:
        - 3
      status: resolved
    - key: gitshim-testmain-already-exists-drops-tmuxkit
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: gitshim-run-guard-tests-unaccounted
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 13 findings (2 BLOCKING, 6 MEDIUM, 5 LOW), all reported resolved in round 2.

Round 2 raised 2 BLOCKING design findings on how the shim finds and calls the real git, both reported resolved in round 3.

Round 3 raised 3 BLOCKING findings on cards 4, 7 and 8 (reflog mark, own-branch read, the shim's `reset` reading), all reported resolved in round 4.

Round 4 raised 2 new BLOCKING design findings, both on card 8.
It creates a `TestMain` that card 7 already landed, and its text drops the `tmuxkit.Main` call.
Its new code and root command meet two repo-wide guard tests with no allowlist entry.
Both are local corrections that the finding text fixes.

Round 4's review also noted, without filing it, that `git reset --pathspec-from-file <empty file> HEAD~1` passes the shim's reading on done card 7.
The claim that git then moves the branch was not run.

No key recurs across rounds.
