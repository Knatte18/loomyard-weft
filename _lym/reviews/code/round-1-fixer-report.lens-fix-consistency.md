```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the change set agrees with the text and code around it.

1. **MEDIUM** — `_lym/landing/summary.md:15-16`, under "A parent dobby drove a nested beam's member runs"
   - **What's wrong:** the change description still says "`hubgeom.ParentOfRecorded` returns the same parent as `ParentOf` and reports whether the pair's origin record decided it. `ParentOf` now calls it." The F1 fix removed `ParentOfRecorded`.
   - **Evidence:** `ParentOf` in `internal/hubgeom/parentof.go` now holds the resolution body itself. `DobbyParents.Of` in `internal/battencli/dobbyreads.go` now calls `fabricengine.ReadOriginFor` and then `hubgeom.ParentOf`. The description states behaviour the code no longer has.
   - **Twin left unchanged:** the bullet that follows, "`DobbyParents` keeps an origin-record answer for good…", still holds but no longer says how `Of` learns whether a record exists.

2. **LOW** — `_lym/landing/summary.md`, the "A live driver's refusal counted as a failing pass" section and the `## Tests` section
   - **What's wrong:** the description names only `passExited` as counting exit 82 as no failure. The F3 fix gave `firstPassExited` the same treatment, and the description doesn't say so.
   - **Evidence:** `internal/dobbyengine/starts.go` now reads `case exit.Code == PassExitCovered || exit.Code == PassExitDriverLive:`.
   - **Missing tests:** `## Tests` lists neither the new DriverLive row of `TestStartReady_RefusalsAndBackoff` (`internal/dobbyengine/starts_test.go`, the subtest "a first pass that left no status file and is no refusal…") nor the extension of `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick`, which now pins that `TickStarts` forgets board-decided parents.

The other changes agree with their surroundings:
- the `DobbyParents` doc comment matches its body;
- the `ParentOf` doc comment matches the folded body, and the file header still calls it the one resolver, as PATTERN-owner-machine requires;
- the `firstPassExited` doc comment matches its switch;
- the overview text matches `driverSettles` in `internal/dobbyengine/runwatch.go`.

Throwaway repositories created: none.

Tool calls:
- grep for `ParentOfRecorded` and the cache names across the code and the change description, to find the twins of the changed text.
- read `_lym/landing/summary.md` lines 1–70: my context did not hold the change description.
