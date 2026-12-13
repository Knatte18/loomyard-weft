```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the F1–F4 fixes and the allowlist fix.

Findings:

1. **LOW**: `internal/dobbyengine/autonomycells.go`, the skip in `CheckAutonomyCells` (`namesRemovedAutonomyRow`). A new write of a removed row's cell is now accepted and silently ignored, not only a leftover one.
   - Input: `lym config beam --layer default --set autonomy_cells.deploy@full=bogus`.
   - The check sees only the stacked file, skips `deploy@full` whatever its value or level, and returns nil. The value is written, `LookupAutonomyCells` drops it, and nothing tells the operator.
   - Before F1 the same write was refused with "names no cell".
   - The doc comment's "A leftover override of one is ignored" understates this.

2. **LOW**: `internal/orchcli/doc.go`, the F4 sentence. It says the relaunch prompt names the beam's stop button unconditionally. `orch-template-exit-relaunch.md` renders that clause only under `{{if .beam}}`, so the prime orch's prompt names only the hub stop button. The unconditional wording predates the fix, which rewrote the sentence without adding the condition.

Checked with no finding:
- **F1 loops:** `deploy@full` is skipped in both, and a bare `deploy` is still refused. The fixer's red-check showed both tests fail with the skip disabled. In the `configcli` row the `deploy` entry sorts first, as its comment says.
- **F2 signature changes:** `Build`, `readDotEnv`, `NamedWorktree`, `readRecordedAnchor`, `anchorRelOrRoot` and the two `expansionDir` callers behave as before for present, absent and unreadable files. The fixer's grep over all `*.go` found no remaining caller of a removed symbol.
- **`pluginsDirName`:** moved to `usersetup.go` with the same value.
- **F3 sentence:** agrees with `resolve` and `peer.gone`, with the no-pidfd case covered by the line after it.
- **Allowlist entry:** restores the one that stood before `Load` had a production caller.

Tool calls made: none.
