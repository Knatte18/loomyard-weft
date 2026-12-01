```yaml
lens: fix-code-correctness
outcome: reported
```

No findings are certain, but two things need your attention.

Task: fix-code-correctness lens over the fix commits 6568cb6a1..f2cebf86d.

1. **LOW (possible flake):** `internal/beamcli/dobbywatch_test.go`, the new `len(boardChange.Slugs) != 0` assertion.
   - `internal/fswatch/doc.go:9` says the package coalesces and debounces nothing.
   - `os.WriteFile` truncates and then writes, so the status write of `a` can produce two events.
   - The first `awaitChanges` ends at the first take that holds `a`. A second event for `a` that arrives later is taken during the board step. That leaves `Slugs == [a]` and fails the assertion although `take` is correct.
   - I did not verify that inotify delivers two events for this write, so the flake is a risk, not an observed failure.
   - A fix would be to wait for the run's events to drain before the board write, or to assert only that the board change's slugs hold no run that the board write caused.

2. **LOW (cost, not a defect):** `internal/dobbyengine/passes.go`, `dropsHeldRun` in `listRuns`.
   - A run that really left also sets `listingKept = false`, so the next tick lists every run once. This is correct and the next full listing resets it.
   - A named slug the last listing never held does not trigger it, which is right.

Traced with no defect found:
- **`listRuns` and `dropsHeldRun`:** with `listedRuns=[a,b]`, `named=[a]` and `fresh=nil`, `listRuns` drops `a`, sets `listingKept=false`, and the next tick does a full read. A failed `RunsOf` returns early and was already handled.
- **`NewRunListing` callers:** `DobbyRunsOf` is the only caller of `NewRunListing`, and it now passes `entryOf`. A nil or empty map reads as no entry. `geom.BoardDir` equals `fabriclayout.BoardDir(prime.HubPath)` in production (`internal/hubgeom/dobbygeom.go:55`). Tests that pass an empty `Geometry{}` only get the not-found board path, which the fixer's tier1 runs of `battencli` and `beamcli` already cover.
- **Added tests:** the fixer's red-check shows the seven new `dobbyengine` tests, the watch test and the listing test each fail with their covered code broken.
- **Loop test:** its `takes==2` counting holds because `listRuns` calls `changed` once per tick.

Further tool calls:
- One `grep` in `internal/fswatch` for debounce, coalesce and the event ops. My context did not show whether the watch coalesces events, which the flake risk in item 1 depends on.
