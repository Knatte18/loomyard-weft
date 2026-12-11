```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I checked each finding fixed as proposed (F1, F2, F4, F5, F6, F7, F9, F10) by building the case where the proposal is wrong.

**Findings**

1. **LOW**: `internal/strandbroker/handlerfacts.go`, `brokeredRuns`, the new `logger.Warn(...); continue` after `ReadRunResult` fails (F4).
   - Summary: a run whose `result.json` stays unreadable is dropped from `Facts.Runs`. It then stops being joinable, so a repeat gated start spawns a duplicate runner for the same kind and target.
   - Evidence: `liveRunToJoin` in `decidestart.go` finds a run to join only by scanning `s.facts.Runs` for `RunnerLive && Result == nil`. A run left out of `Runs` can never match.
   - This is the duplicate-run outcome the review's own F5 warns about. It needs a persistently corrupt result file with a live runner.
   - The read itself is locked: `state.ReadJSON` and `state.WriteJSON` share a lock file, so a half-written read is unlikely.
   - Keeping the run in the list with `Result` nil and only logging would keep it joinable. The proposal does not say which to do.

2. **LOW**: `internal/loomcli/arm.go`, `armServing(..., false)` through `requireTentedRelaunch` (F2).
   - Summary: with the loom-recipe refusals off, `armAt` still calls `loadRouting`, which calls `loomrecipe.Routing(c.recipe, ...)`. A seed naming a recipe no embedded recipe carries is therefore still refused in a relaunch, with a `Routing` error.
   - Evidence: `armAt` runs `c.loadRouting()` unconditionally after wiring, and `recipeRouting` returns an error for an unknown recipe. The F2 test only seeds `batten`, which does resolve, so this path is untested.
   - The review proposed calling `loadRouting` only where the runner needs it. The runner and reed engine need no routing, so the call is unnecessary for these kinds.
   - Reachability is low: `shedrun.WriteSeed` validates the recipe name.

I found nothing wrong with F1, F5, F6, F7, F9 or F10:
- **F1:** `websterRunResult` records pass or fail only when `Gate` is non-nil, and the table test pins all three cases.
- **F5:** `shuttleRunRoot` now runs before `MkdirAll` and `cmd.Start`, so no failure can follow a live spawn.
- **F6:** the `continue` leaves `RunDir` empty, as intended.
- **F7:** `shuttleSpecOf` casts the string straight to `render.Anchor` without going through `UnmarshalJSON`. The legacy spellings `top` and `below-parent` were therefore never mapped on this path, so refusing them loses nothing.
- **F9:** the doc and overview rewording is consistent with the Handler section.
- **F10:** `runAndSync` returns `fmt.Errorf("%w ...")`, and `RunE` prints `err.Error()`. The message text matches the old `%v` composition, and the busy skip is preserved.

**Tool calls**
1. `grep` of `WriteRunResult` and `ReadRunResult` in `internal/strandbroker/rundir.go`: my context lacked whether the result file is written and read atomically (it is, under a shared lock via `state`).

No throwaway repositories created.
