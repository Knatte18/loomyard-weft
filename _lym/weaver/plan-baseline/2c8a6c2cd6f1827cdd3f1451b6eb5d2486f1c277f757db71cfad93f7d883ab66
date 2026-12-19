# Card 12 — reportengine-rig

**Create:**
- `plan:internal/reportengine#world.taggedRun` -> `func (w *world) taggedRun(slug, sha string, hour int, seed string, loom []shedengine.HistoryEntry, extra map[string]string, batten ...shedengine.Status)`

**Edit:**
- `internal/reportengine#world.fullRun`
- `internal/reportengine#tapestryRun`
- `internal/reportengine#stopRun`
- `internal/reportengine#TestComputeCostPerRun`
- `internal/reportengine#TestCompute_Weeks`
- `internal/reportengine#TestComputeTiming`

**Delete:**
- `internal/reportengine#landedRun`
- `internal/reportengine#landedRunWith`

**Uses:**
- `internal/reportengine/doc.go`

**Move:**
- `internal/reportengine#world.wakeRun`
- `internal/reportengine#motifRun`
- `internal/reportengine#world.exactRun`

**Intent:** Give `internal/reportengine`'s rig one shared history builder (D3), with no change to what any test asserts and none to production code (D1).

`world.taggedRun`, in `fake_test.go`, is `landedRunWith` moved onto the world:
it commits each batten status in the hours before `hour`, keyed by `sha`, and tags the run of `slug` at `hour` with the seed, a done status over the loom history, and the extra files.
- `world.fullRun` keeps its signature and its slug-keyed batten snapshots, and tags its run through `taggedRun` with the tapestry seed, its entries followed by the Finalize entry, and no batten status;
  so the wakes, rounds and weeks tests, which build their runs through `fullRun` and `world.wakeRun`, build them through the shared builder.
- The timing, cost and weeks callers of `landedRun` and `landedRunWith` call `taggedRun`: `TestComputeTiming`, `stopRun`, `tapestryRun`, `TestComputeCostPerRun` and `TestCompute_Weeks`.
- `world.exactRun` tags over a records commit with a trailer and stays its own builder.
- The run builders the test files declare beside the rig move into `fake_test.go`, unchanged: `world.wakeRun` from `wakes_test.go`, `motifRun` from `cost_test.go` and `world.exactRun` from `landings_test.go`,
  so `fake_test.go` holds every builder of a run in the world.

`fake_test.go` stays the package's rig and adds no new kind of stand-in.

**ImpactSummary:** Test-only inside `internal/reportengine`; two timing helpers become one world method, six test members change their calls.
