```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F2 fix covers every site and test in its sets (F2 only; F1 is held by the parent and was not fixed).

Findings I left unchecked: none.

The search found every statement that the command runs under placement updated, apart from the items below. No remaining test in `flow_test.go` pins an after-place call for a window moved into the grid.

1. **MEDIUM**: `internal/kwinplace/flow.go`, `Request.WhenPlaced` doc ("called once the placement of a window put in a desktop's grid has ended").
   - The code does not hold this when `Apply` succeeds and `run.record` fails. `run.applied` is then true but `placedOn` stays `""`, so `WhenPlaced` is never called.
   - The fix introduced two meanings of "in a grid": `applied` gates the command, while `placedOn` (applied and recorded) gates `WhenPlaced`. The doc should say "put in a desktop's grid and recorded".
   - `AFailedRecordRunsNoCommandForAWindowMovedIntoTheGrid` drives this path and sets no `WhenPlaced`.
2. **LOW**: `internal/kwinplace/flow.go:1`, the file header, untouched but reached by the change ("from recording the window to the command that follows it").
   - No command now follows a window moved into a grid, so the header describes the old flow.

Tool calls:
- One `git grep` over the whole repository for window-command, after-place and placement-child wording: my context held only a search limited to `internal`, `docs`, `contracts` and `_lym`, run before the edits.
