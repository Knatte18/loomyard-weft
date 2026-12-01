```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each proposal the fixer carried out (F1, F2, F3, F6–F11).

1. **MEDIUM — `internal/beamcli/dobbywatch_test.go`, the `boardChange` assertion (F7)**
   - **Summary:** The new assertion `len(boardChange.Slugs) != 0` can fail on a correct `take`, so the test can flake.
   - **Case:** The first `awaitChanges` ends at the first take that holds a slug. `internal/fswatch/doc.go:9` says the package "coalesces and debounces nothing: one filesystem change is one Event". `os.WriteFile` on a new `status.json` is create, truncate or write, then close, which can raise several events.
   - **Effect:** A second event for `a` that `forward` records after that take is returned by a later `take`. The board step's `awaitChanges` gathers it, and the test fails with `Slugs = [a]` although `take` clears correctly.
   - **Fix direction:** Let the run's events settle before the board write. For example, drain `events` until quiet, or call `take()` once more after the run write has settled. Or assert only that the slug set is not stuck, for instance by checking that a `take` straight after a drain returns nothing.

2. **LOW — `internal/dobbyengine/passes.go`, `listRuns` and `dropsHeldRun` (F2)**
   - **Summary:** A run that has really left still costs one extra full `Runs` listing on the following tick.
   - **Case:** A named run that tore down is held in `d.listedRuns` and absent from `fresh`, so `listingKept` becomes false.
   - **Bound:** The cost is one full read per departure. It is not an unbounded loop, because the full listing no longer holds the run. This is the behaviour the review asked for, so I name it only as a cost.

3. **LOW — `internal/pairteardown/runread.go`, `NewRunListing` (F6)**
   - **Summary:** Test callers that pass `Geometry{}` now judge the board from an empty `BoardDir`, not from the prime's board.
   - **Case:** `internal/beamcli/dobbypairanchor_test.go:232` calls `DobbyRuns` with `Geometry{}`. The listing previously read `fabriclayout.BoardDir(prime.HubPath)`.
   - **Effect:** Those tests now get a "no entry" board reading. They pass today, so the board path they pin is unchanged.
   - **Production:** `internal/hubgeom/dobbygeom.go:55` sets `BoardDir` to the same path, so production behaviour is identical.

I found no concrete breakage for F1, F3, F8, F9, F10 or F11.
- **F1:** `ReservedPrefix` is only exported, and its value is unchanged.
- **F8:** The `takes == 2` assumption holds, because `listRuns` calls `changed` once per tick.
- **F9:** A done entry gives `Released` false by `IsEmptyStatus`.
- **F11:** The doc claim matches `dobbyWatchDirs`.

Tool calls:
1. `grep` in `internal/fswatch/*.go` for debounce and coalescing. My context lacked the watcher's event semantics, which finding 1 rests on.
