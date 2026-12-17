---
round: 1
ledger:
  - key: host-git-wrapper-blames-policy
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-git-worktree-root-newly-refused
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: start-doc-comments-omit-host-git-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the review approved the diff, finding that every start path in a hub reaches the host git check before a session exists.
Three LOW findings were raised, all in `internal/shuttleengine`: misleading wrapper text in `checkHostGit` (F1), a newly refused worktree root with no git checkout (F2), and two doc comments that omit the new refusal (F3).
None is gating.
