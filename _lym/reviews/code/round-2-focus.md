---
round: 2
focus:
  - "A run whose code worktree is detached while the dobby is running: trace the pass's scoped catch-up (internal/battencli/catchup.go#catchUpRun, called from internal/battencli/wire.go) and the dobby's owed catch-up (internal/dobbyengine/passes.go, reportDetached), and settle whether the detached run is reported once, as the board entry asks, and whether the docs state the behaviour the code has."
  - "A run owned by another machine whose pair on this machine is detached: trace internal/dobbyengine/catchup.go#CatchUp into the hand-over and its pair push (internal/pairteardown/handover.go), and settle whether the catch-up succeeds, what it reports, and whether the hand-over still happens once the branch is back."
  - "The detach read in internal/battencli/catchup.go#readRunForCatchUp and what it calls in internal/fabricengine/detach.go: settle what git it runs per pair, which of its failures fail the whole catch-up, and whether the head and detach-marker cases are read correctly."
---

The entries cover the paths where a detached run meets a catch-up.
