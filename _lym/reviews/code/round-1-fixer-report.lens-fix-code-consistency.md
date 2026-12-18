```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the fix's consistency with its surroundings: F1–F4's sets.

Sets left unchecked: none.

1. **BLOCKING: the F2 build-failure branch still drops the farm's skips** (`internal/gatecli/farmroute.go:927`, `result.farmSkips = farmSkips` then `e.report`).
   - `report` returns `e.reportBlocked(run)` when `result.buildFailed` (`run.go:832-833`), and that call never sees the result.
   - `reportBlocked` returns `runEnd{code, halt, ran, blocked}` with no `farmSkips` (`build.go:176-188`).
   - The case F2 names therefore still omits its skips from the closing line.
   - No row catches it: the "local build fails" row has a crashed farm attempt with no skips.

2. **MEDIUM: the refusal exits also drop the count** (`farmroute.go`, `retried.farmSkipsRanHere = retried.refusal == ""`).
   - `report` returns `runEnd{code, halt}` for any `result.refusal` before it calls `farmSkipTally` (`run.go:829-831`), so that `false` is never read.
   - A refused local attempt after the farm, or a refused build from `runBuild` (`build.go:55-56`), loses the farm's skips.
   - These are the same F2 kind of early exit: the tests ran on neither machine.

3. **MEDIUM: a peer rerun's own end loses the first attempt's skips** (`farmroute.go`, `rerunOnPeer`).
   - `rerun.farmSkipped` is added only on the two halt returns ("no peer" and "ran nothing").
   - When the peer rerun runs, `runFarm` sets `result.farmSkips` from the rerun's own skips only.
   - So a first attempt that skipped, followed by a peer rerun with no verdict (`return e.report` in the `after != nil` branch), tallies 0, and the closing line is missing.
   - The local twin, `rerunAfterFarm`, carries the first attempt's skips in that case.

4. **LOW: the package doc was not updated alongside `docs/gate-farm.md`** (`internal/gatecli/farmdoc.go`, the paragraphs ending "A tier whose counter kind cannot select tests is rerun whole instead.").
   - It describes the same placement and rerun rules.
   - It does not say that on a machine keeping the row off, the whole rerun goes to a peer and fails when tests skip there too.

Calls made (5):
- grep for `farmSkipped`/`farmSkips` uses across `internal/` and `docs/`: the earlier grep predates the edits.
- grep of docs and package docs for farm-skip prose: only one span of `gate-farm.md` was in context.
- grep for `runEnd{` and `e.report` exits: needed the post-edit list of early exits.
- `farmdoc.go:255-345` and `run.go:826-835`: neither span was in context.
- grep for `reportBlocked` and `runBuild` results (two calls: the first located the file): `build.go` was not in context.
