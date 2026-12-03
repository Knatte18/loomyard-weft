```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: checked whether the fix covers every member of F1's set (operator-started sessions reaching a task worktree's `Runner.start`) and F2's set (launch sites).

**Findings**

- LOW — `internal/shuttleengine/claudeengine/launchroom.go:66`, the `spec.ConfigRole == agentconfig.RoleAgent` guard.
  - The guard exempts only `RoleAgent`. The orch's `StartSession` calls (`internal/orchcli/start.go:937,955,964`, `ConfigRole: RoleOrch` at `start.go:239`) are not exempted.
  - I did not establish the orch's worktree kind. `hubgeom.EngineWorktree` returns `WorktreeTask` as the default (`internal/hubgeom/engineworktree.go:81,86`), so an orch launched from a task-kind location would now wait.
  - `docs/reference/claude-accounts.md:185` says orch sessions do not wait. That holds only if the orch never starts in a task-kind worktree, and I did not verify it.
  - Every other `StartSession` caller (`loomshed` sampler, `landingshed` PR reviewer) runs under a lym-set role, not an operator-started one. The only other caller of `Runner.StartSession` is `shuttlecli/agent.go:99`, the operator agent, which the fix covers.

- F2 is covered. `r.launch(` has one production call site (`run.go:694`), and the wait now runs on every attempt right before it.

- F3 is covered. `waitWhileCovered` still has its other callers unchanged, and `start` now rechecks the pause after the room wait.

**Tool calls**
1. A grep for `StartSession(` and `.launch(` callers, `ConfigRole:` sites, and the `Role` constants: my context lacked the caller set.
2. A grep for `WorktreeTask` uses: my context lacked which sessions can run in a task-kind worktree.

Created no throwaway repositories.
