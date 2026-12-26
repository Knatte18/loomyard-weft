---
round: 1
ledger:
  - key: worktree-step-phrasing-gaps
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1: one finding (F1). The first phrase group of the worktree step in `internal/boardengine/outsidesteps.go` misses common ways of asking for a worktree on another hub, such as use or run in a throwaway worktree, tear down and spin up. The finding gives the exact alternatives to add, leaves the other patterns and the command group unchanged, and asks for no new test row.
