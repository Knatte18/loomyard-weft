```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F2 change set (commit `c4ff202d7`), looking for wrong results, broken callers and tests that pass with the defect in place.

Findings:

1. **LOW**: the rewritten `Request.WhenPlaced` doc in `internal/kwinplace/flow.go` states a behaviour the code does not hold.
   - The doc says "called once the placement of a window put in a desktop's grid has ended".
   - Input: `Apply` succeeds and `run.record` then fails. `applied` is true but `placedOn` stays "", so `WhenPlaced` is not called.
   - That window is in a grid, gets no command and gets no watch. The missing watch predates the fix.
   - The fix now separates "moved into a grid" (`applied`) from "moved and recorded" (`placedOn`), and the field comment says "put in a desktop's grid and recorded". The `WhenPlaced` doc should say recorded too.

2. **LOW**: the new "did not move into a grid" wording (`Place` and `NewFlow` docs, `doc.go`, `template.yaml`, `docs/overview.md`) overstates one failure path.
   - Input: `apply.js` runs to the end, moving and tiling the window, but reading its report from the journal or parsing it fails (`Runner.Apply` returns `runScript` or `ParseApplyReport` errors).
   - `applied` stays false, so `afterPlace` runs for a window that may already be in the grid, and the command can snap it away.
   - This is rare, and the command ran on this path before the fix too.

Checked with nothing to report:
- **Successful placement:** `WhenPlaced` runs, then `Place` returns a nil warning without calling `afterPlace`.
- **Command still runs:** a failed `Apply`, a failed create, a lock timeout, a window that never appears and mode off all leave `applied` false.
- **Cancel:** it returns before the new branch.
- **Retries:** a record error is not retryable, and `applied` would persist across attempts anyway.
- **Moved window closed before the apply:** `apply.js` skips it and the command is not run, which is harmless.
- **Callers:** `placeHandedWindow` still holds, and `TestPlaceWindowChild` only exercises placements that never apply.
- **Tests:** the changed assertions that expect no command fail with the old unconditional call. `AFailedRecordRunsNoCommandForAWindowMovedIntoTheGrid` also fails if the gate is `placedOn != ""` instead of `applied`.

Tool calls:
- One Bash call reading `internal/kwinplace/apply.js` and `Runner.Apply`/`runScript` in `runner.go`: my context did not show whether `Apply` can succeed without moving the window, or fail after moving it.
