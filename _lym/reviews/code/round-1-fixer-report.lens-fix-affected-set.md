```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix change set.

**Findings left unchecked:** none of the set-premised ones (F1, F2/F6, F3, F5, F8, F9).

**Findings:**

1. **MEDIUM**: `docs/overview.md:495`, a sibling of the F6 change that was not updated.
   - It still says: "A released task's Queue cell numbers it in start order only when no dependency holds it, and otherwise names what does."
   - After F6, a task that no dependency holds is also left unnumbered while its parent's open front task is running or held. `startOrder` in `internal/boardengine/render.go` and the new sentences in `internal/boardengine/doc.go` both say so.
   - The "only when" condition is therefore no longer sufficient, and the overview states a behaviour the code does not hold.
2. **LOW**: the rows F9 added to `internal/configcli/boardrefresh_integration_test.go` still leave one `BoardSettingKeys` entry undriven.
   - The table drives the desktop, gate, beam and profiles modules, but not `boardengine.ConfigSpec().Name: {boardengine.DefaultRecipeKey}`.
   - F9's premise was that a wrong module or key name in a row other than desktop would pass the gate. That still holds for the board row.

**Checked with no gap:**
- **F1:** the added non-comment lines of the branch's Go diff hold no literal `module.key` string.
- **F8:** the `lym config` write paths are `--set`/`--unset`, the editor, the menu and both reconcile paths. The other `configsync`/`configengine` writers (fabric clone and reconcile, hubreconcile, dobby reinterpret, harden) are not `lym config` writes.
- **F3:** each read in `readBeamMode` other than the worktree stat now degrades per value.
- **F2:** `queueCell` is the only numbering site. The remaining `unmetDependencies` users are the After cells and the view's waits-on list, not the queue number.

**Tool calls:**
- Grepped the branch's added Go lines for literal key names, because my context did not hold the whole branch diff.
- Grepped for the callers of config writes and reconciles, because my context held only the `configcli` ones.
- Grepped `internal` and `docs` for the symbols and wording of the queue hold rule, because `docs` was not in my context.
- Grepped for re-render and Settings wording (output truncated to a preview), because the sibling docs were not in my context.
- Grepped `docs/overview.md` around the Settings paragraph, because my context did not show it.
