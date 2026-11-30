```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings (read-only).

**Findings**

1. **LOW**: `internal/hubreconcile/walk.go`, `walkHub` doc comment. The new `beamDeferred` skip is missing from the list of what counts as skipped.
   - The comment still says "It reports whether any step was skipped. The hub-wide write is skipped when …, and a worktree when it is mid-merge. A failed carry counts as skipped too."
   - The body now has `skipped = hubWideSkipped || beamDeferred || carrySkipped || primeSkipped`.
   - The twins in `hubreconcile/doc.go`, the log message and the `reconcileHubWide` doc were all updated.

2. **LOW**: `internal/hubreconcile/walk.go`, `reconcileHubWide` doc comment. The unchanged sentence still says every per-task setting moves and leaves the board file.
   - It reads "A per-task beam setting the board's beam.yaml holds moves into the prime's own beam.yaml, committed in the prime, and the board's file without it joins the commit."
   - A refused value now stays in the board file, and `changed` is false when every setting is refused.
   - The `hubreconcile/doc.go` and `beamdefaults.go` twins say this.

3. **LOW**: `pattern/PATTERN-config-layers.md`, per-task section. The section now contradicts itself within a few lines.
   - It opens "The hub's default `beam.yaml` holds none of these keys".
   - The added sentence says "A value the key does not take stays in the board's file".
   - The sentence appended to the Config reinterpretation Rule line also says the settings still held "move into the prime's own `beam.yaml`", with no exception for a refused value, a key the prime already sets (dropped, not moved), or a deferred move. It does point to the per-task section.

4. **LOW**: `internal/dobbyengine/hubdefaults_test.go`, file header. "They move into the prime's own beam.yaml and leave the default file."
   - The same file now has rows where a quoted boolean, a number and an envsource marker stay in the hub file.
   - The twin header in `hubdefaults.go` got the "stays" sentence.

5. **LOW**: `internal/hubreconcile/beamdefaults.go` lines and `reinterpret.go:99`. Kept lines now go out under a notice prefix that says they were carried across.
   - `notifyReinterpretations` mails "changed what a value in the hub's config means, and the reconcile carried the hub's files across: …".
   - A refused-and-kept line now travels under it, including on a walk that moved nothing.
   - The line itself says "stays in the hub's default file", so a reader is not misled about the value, only by the preamble. The reinterpretation notice also carries flagged values, so this is minor.

Outside my lens, in one sentence: `Moves()` was exported, but its only caller is inside `dobbyengine`, since `hubreconcile` uses only `Leaves`.

**Tool calls**
- `grep` across `.go`, `.md` and `.yaml` files for other descriptions of the move, the refusal and the stale stamp, because my context held only the files the fixer opened.
- Read `hubreconcile.go` (`Ensure` and `EnsureOrWarn` docs) and `notifyReinterpretations` in `reinterpret.go`, and grepped for `Moves()` callers, because none of these were in context.
