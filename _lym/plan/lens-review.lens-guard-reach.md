```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: whether each guard, refusal or branch the cards add can be reached, and whether a guarded site recurs unguarded.

**Findings**

1. **BLOCKING — Card 12, `placementModeFrom` (D3, the window placement mode).** The card hoists `chain.Places[source]` ahead of the guard that protects it, so the inheriting case panics.
   - Today the read is safe because of the switch order. The inheriting case is tested first, and `internal/reedcli/placewindowchild.go:224` says "a source past this case is always a place of the chain".
   - Card 12 has `windowPlacementMode` pass `chain.Places[source].Name` as an argument, so the index runs before the inherit decision.
   - When the template decides, `LookupWithSource` returns `TemplateSource`, which is `-1` (`internal/dobbyengine/tasksetting.go:307` and `:361`).
   - Today that state reaches the inherit case and never indexes. After card 12 it evaluates `chain.Places[-1]` and panics with index out of range.
   - Every task with no `window_placement` set in its chain reaches this state. That is the default.
   - Card 12's table rows build literal place names, so they never see the panic.
   - Fix: give `placementModeFrom` the source index and the chain's place names, and index only past the inherit case. Or have the caller compute the place name only when `source != dobbyengine.TemplateSource`.

2. **LOW — Card 3, `recordedPaneWindow` rows (D2, the strand-window target).** One planned row covers a state that cannot occur.
   - The row "the first recorded id the listing holds wins over a later one" needs more than one recorded id.
   - The only producer, `recordedPaneIDs` (`internal/reedengine/selvagepane.go:235-240`), returns at most one id: the Selvage pane.
   - Fix: drop the row, or say it guards a future invariant.

3. **LOW — Card 3, `recordedPaneWindow` (D2).** The pane-to-window lookup the card extracts recurs outside the new function.
   - `ensureShellWindowLocked` resolves the same Selvage pane against `list-panes -s` through `shellWindowOf` (`internal/reedengine/selvagepane.go:225-231`). That is the same rule, already pure, and card 2 also relies on it.
   - Card 3 creates a second function for this one decision, and neither card puts `shellWindowOf` in a table.
   - Fix: reuse or table `shellWindowOf` for stage one, rather than adding `recordedPaneWindow` beside it.

**Per guard (reachable unless noted)**
- Card 2 `planShellEpisode`: all four branches are reachable. Its inputs are read after the listed-window early return, as today.
- Card 3: `recordedPaneWindow` is reachable when Selvage is recorded, though its multi-id row is not (finding 2). The `markedStrandsWindow` stage is reachable.
- Card 4: all three stages are reachable, through `refuseLiveForeignSessionLocked` and the lifecycle report.
- Card 12:
  - `placementModeFrom` is unsafe on the template source (finding 1).
  - `windowHubOf`, `windowTitleFallback`, `titlePrimeName` and `retileSlug` are reachable.
- Card 13: `tentedRemoveFlagRefusal` is reachable from `remove.go:160` behind the kept nil check of `tentedReed`.
- Card 14: removing `deferHubRelease`'s `os.Chdir` is safe on every path that still sets the cwd.
  - Every `t.Chdir` caller registers its restore after `deferHubRelease` (`smoke_resume_test.go:93`/`95` and `:207`/`209`, `smoke_lifecycle_windows_test.go:34`/`36`).
  - Cleanups run last-in first-out, so the cwd is restored before the release probe.
  - The card names only `TestSmokeClaudeResumeRecallsCodeword`, but `TestSmokeCrashRecovery` (until card 16) and `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` (until card 19) follow the same order.
- Card 7: the sole-strand add-after-remove step is reachable, since Selvage keeps the session alive.

**Tool calls**
- I read `dobbyengine.LookupWithSource` and `lookupWithPlace`, to learn what source index the template path returns; my context lacked it.
- I grepped `TemplateSource`, the cleanup order in `smoke_resume_test.go` and `smoke_lifecycle_windows_test.go`, and `shellWindowOf`. My context lacked the constant's value, the registration order and the existing Selvage-window lookup.
