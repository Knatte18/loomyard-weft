```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked every sentence the fix added or rewrote that states a fact about the code. No findings.

Claims checked:
- D1: "`boardengine.RewriteRunSettings` passes over an entry whose `run_settings` is empty." This holds: `internal/boardengine/runsettings.go:42` skips the entry with `continue`. The entry's `account` is a separate field from `RunSettings` (`internal/boardengine/task.go:55`, and `task.Account` in `ownerset.go:346`).
- D1: the letter list is committed "in the walk's hub-wide step, before any entry's `account` field or worktree's beam.yaml is renamed". The code's order fits this:
  - `walkHub` runs `reconcileHubWide`, then `carryMovedRunSettings` only when the hub-wide step was not skipped, then `reconcileWorktree` (`internal/hubreconcile/walk.go:145-157`).
  - The doc comment at `walk.go:120` says "A committed hub-wide write is followed by the carry of the board entries' run_settings."
- D1: "as when the hub-wide step is skipped, waits for a later walk". With the hub-wide step skipped, the entry carry does not run, so entry renames wait as the code stands. `reconcileWorktree` still runs and would still rename beam.yaml, so the sentence states new behaviour the extended step must add. It is not a false claim about existing code.
- The D3, D9 and D12 text for an unset list, and the new tier0 and tier1 criteria, describe design and claim nothing about current code beyond the points above.

Throwaway repositories created: none.

Tool calls:
1. Grepped `internal/hubreconcile/*.go` for the commit order and the run_settings carry, because my context held only parts of `walk.go`.
2. Listed `internal/configengine` to look for an unset-versus-default notion. Nothing relevant came up, and the fix made no claim about it.
3. Grepped the claude config struct fields, to see whether a list key can be absent. It only showed how fields are declared, and the fix made no code claim about it.
