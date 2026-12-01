```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I checked whether the changed text and its twins and siblings still agree.

**Findings**

1. **LOW**: `runLimitWait` in `internal/shuttleengine/usagelimitwait_test.go` still has a fallback the fix made unreachable.
   - The fix now calls `saveRunState` before the directory goes read-only.
   - The block after Wait still reads `if row.readOnlyRunDir && err == nil && !found { // No write reached the directory, so the run's own copy is the only record. record, found = h.run.state, true }`.
   - With `run.json` always on disk for those rows, `loadRunState` returns `found == true`, so the branch never runs and its comment no longer matches the harness.
   - The fix changed one half of the pair and left the other as it was.
   - Removing the branch is cleanup the review never asked for. A reader would still notice the stale comment.

**No findings on the rest**
- **Wait-record twin:** The runner-level path (`HoldAtUsageLimit`, `updateUsageLimitWaits`) has no `Run` handle and no deadline, so it needs no `unrecordedUsageWaits` twin.
- **Writers of `run.state`:** The other writers that reload `run.state` are `Run.Stop` and `stopForRelaunch`. `observePause` covers the relaunch case, and `Stop` makes the record terminal.
- **Doc comments:** The comments on `beginUsageLimitWait`, `finishUsageLimitWait` and `observePause` still hold. Their claim that the run's deadline counts a wait the record never took is now true across later writes too.
- **Inventory rows:** The shuttlefake row, and the `fakeEngine` and `*Reed` rows in `shuttle-reed.md`, name the five stand-ins. The `Pattern-Departure` trailer in the commit names the same five. The two lists agree.

**Further tool calls:** none. My context already held every changed file and the rubric.
