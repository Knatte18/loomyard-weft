---
round: 1
focus:
  - "internal/dobbyengine/runwatch.go watchStop with the derived-state code (runfsm and the RunView builder): over every path a run takes once its child is done, including a failed, blocked, paused or retried Land or Worktree-Teardown row, does each failure, halt or pause still owe its line, and does a normal landing owe exactly one, at `landed`?"
  - "internal/dobbyengine/runwatch.go watchRun's dedup of stops: now that a `done` child is no stop while the dedup still compares ChildState and Episode against the last remembered reading, can a real stop over a done child be swallowed, told twice, or lost after a retry or a daemon restart?"
  - "A derived state of `landed` reached while Worktree-Teardown has failed or is still running: what lines does it owe, and is the Worktree-Teardown failure line the board entry expects still posted?"
  - "The one landing line at the `unattended` level: do beam.land_notice, the kept Level past Land and the LandNotice copy leave the orch hearing of each landing through one line, as the board entry expects?"
  - "contracts/orchrole/orch-role.md [run watch] passage: is the new rule for a `landed` line right for every line that can carry that state (a reason, a died wait, a motif run), is it consistent with the rest of that document, and do other docs or specs in the repository still describe a finished child as a stop?"
  - "internal/dobbyengine/runwatch_test.go: do the new and changed TestRunWatch cases check what their names say, is the edit to existing expectations covered by the loosened-check rule, and is any new case duplicating an existing one?"
  - "_lym/landing/summary.md: check its claims against the code, among them that a done child always reads as landing or a stronger derived state, that every other stop is unchanged, and the Merge danger door and blast radius given the orch-role contract change."
---

Seed focus for round 1.
The diff is small, so the weight falls on the paths around the changed predicate more than on the changed lines.
