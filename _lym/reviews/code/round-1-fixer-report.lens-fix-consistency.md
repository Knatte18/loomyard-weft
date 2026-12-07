```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round's change set against its surroundings.

1. **LOW**: `_lym/landing/summary.md`, "To check by hand", first bullet.
   - "The move has been seen only against a scripted farm, in the new row of `TestFallbacksOverAScriptedFarm`" is stale.
   - The fix added three more rows for the move to that test: fails here, skips here too, and gets no local slots.

2. **LOW**: `internal/gatecli/farmroute.go#runSkippedHere`, `result.record.Launches = append(result.record.Launches, again.record.Launches...)`.
   - The merged record keeps the farm's `Host`, but now also holds launches measured on this machine.
   - `internal/gatecli/report.go:269-273` adds every launch of a record into its group, which is keyed by host. Local launch and package seconds are therefore reported under the farm host.
   - A moved package also appears twice, although the `RunRecord.Launches` doc in `internal/gateslot/runlog.go` says "per package whose test binary ran".
   - `wall_seconds` still holds the farm's time alone, so that group's package seconds and wall seconds no longer cover the same runs.
   - The review's F8 fix asked for this append.

Nothing else disagrees: the fail-on-cannot-run wording matches across `farmroute.go`, `farmdoc.go`, `docs/gate-farm.md`, the summary and `toolSkipLine`. The capability-skip twins in the stencil, `green.go`, `run.go` and the docs agree.

Throwaway repositories: none.

Further tool calls:
- One grep over `internal`, `docs` and `contracts` for twin statements of the changed wording, because my context held only an earlier, narrower search.
