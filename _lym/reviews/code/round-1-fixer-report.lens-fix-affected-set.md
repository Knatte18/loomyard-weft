```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix, covering each set-shaped finding.

Unchecked findings: none. F1, F2, F7 and F10 were rerun by search. F5, F6, F9 and F11 were checked from context.

Findings:

1. **LOW**: `internal/hubreconcile/walk.go`, the `reconcileHubWide` and `walkHub` doc comments. Both are stale twins of the F1 and F2 behaviour.
   - `reconcileHubWide` still says "A per-task beam setting the board's beam.yaml holds moves into the prime's own beam.yaml, … and the board's file without it joins the commit". A refused value now neither moves nor leaves the board file. The only line the fix added there is about `beamDeferred`.
   - `walkHub` still lists only the unreachable board, a mid-merge worktree and a failed carry as what counts as skipped. `skipped` now includes `beamDeferred`.

2. **LOW**: `pattern/PATTERN-config-layers.md`, the per-task section. The bullet still opens "The hub's default `beam.yaml` holds none of these keys", while the sentence added a few lines below says "A value the key does not take stays in the board's file".

3. **LOW**: `internal/hubreconcile/beamdefaults.go`. F1 added a new skip path, `!slices.ContainsFunc(settings, dobbyengine.HubDefaultSetting.Leaves)`, which returns `lines` without opening the prime when every value is refused. No hubreconcile test reaches it. The new tests cover mid-merge, an uncommitted edit, an untracked file, a failed commit and a failed board write. So nothing pins that a refused value stays in the board file through `Ensure`, that its line is mailed, or that the stamp is written.

The other sets are covered:
- **F10:** both `setModule` call sites pass the right keys (nil for `--unset`), and the editor path is the only user of `refuseDefaultDeniedEdit`.
- **F1:** `MoveHubDefaultsToPrime` is the only route that carries a board value into the prime.
- **F6 and F11:** both named branches and both files have rows.

Outside this lens and not a finding: the walk's prime step (`reconcileWorktree`) could still commit an operator's uncommitted `beam.yaml` if the reconcile rewrites that file. That behaviour predates this fix.

Tool calls:
1. `git grep` for statements of the move and drop behaviour: my context did not show the repo-wide sites.
2. `git grep` for `DefaultDenied`, `setModule`, `reconcileHubWide` and `Reinterpretation` sites, plus the return lines of `beamdefaults.go`: my context did not show the repo-wide callers.
