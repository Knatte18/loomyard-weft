```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, key, behaviour or message the diff changes, I found what reads or describes it outside the changed lines and checked whether the diff keeps that set right.

**Affected sets, covered or not**

- **`PlanAheadRecord.Parked` (bool → row name) and new `last_yield`:** no non-test reader outside `dependencyawait.go`. `PATTERN-sole-parsers.md` gains `ParsePlanAhead`. `loomshed/doc.go` updated. Covered.
- **`refusedParentWayForward` → `parentFailedPushWayForward(parent, owed)`:** no remaining reference to the old name. Its one other caller is `parentPushState`, which passes `owed=false`, so it keeps its behaviour. Covered.
- **`pairMergeBase` now uses the branch-point rule; old body kept as `parentMergeBase`:**
  - `driftwiring.go:137/148/186` feeds `checkMain` and `driftengine.Deps.BranchPoint`, read by `await.go:77` and `baseline.go:211`, both via `CheckMainCapture`. Consistent.
  - `aheadwiring.go:119` (goto guard) and `subjects.go:128` (`taskMergeBase`, switched to `parentMergeBase`) match what the summary says.
  - `darnwiring.go:4` header still names both readers correctly.
  - Covered.
- **`gitFacts` (driftcli), now reading `landingshed.BranchPoint`:** doc comment updated. I found no import allowlist naming `driftcli`; `cmd/lym/configstrictness_test.go:79` lists packages but is not an import allowlist. Covered.
- **New rows Ahead-Await and Dependency-Await, and Plan-Bouncer's `on_done`:**
  - Updated: recipe header lists (`jacquard-recipe.yaml:11-12, 22-23`), `interruptpolicy.go`, `reportengine/timingspans.go`, and the stage numbers in `battencli/overview_test.go`.
  - Updated: the `loomrecipe` tests (blocks, progress, entry numbers, past-approval, shape), `shedbuild` minimal config, and the `shedrecipe` conformance, fixture and `TestNames`.
  - Updated: `docs/overview.md:1090-1093`.
  - Left as is: `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml`. It is a pre-Motif snapshot fixture, so it is correctly unchanged.
  - Left as is: `docs/research/.../producers.tsv`, a measurement report and exempt.
  - Covered.
- **New `Env.DependencyAwait`, `Landing.OwedPushWayForward` and `InnerRunDeps.ChildProgress` seams:** `wire_seams_test` (batten and loom), `envkit` `FullEnv`/`nilLegal`, and the `//lym:seam` lines are all updated. Covered.
- **New `ChildProgress` resets Run-Shed's respawn count:**
  - The row's own `Call` is updated.
  - The outside reader of the same count, `battenshed.RespawnCapReached`, called from `battencli/dobbynotice.go:106`, is not updated (F1).
  - Docs describing the count are stale (F2).
  - Not covered.
- **Landingshed and shedrecipe `doc.go` describing `MergeParent`, `BranchPoint` and the DependencyAwait entry:** updated. Covered.
- **Commit messages and departures:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range. No pre-existing assertion was widened outside the renumbered stage strings, which follow the new rows. The directive declares no PATTERN changes, so nothing is owed. Covered.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/battenshed/innerrun_memory.go:210-218`.
  - `RespawnCapReached` still treats only a status-file write as progress. Its caller passes only the status file's modification time (`internal/battencli/dobbynotice.go:106`).
  - So a progress-record write after the last respawn reads as "capped". Meanwhile the row itself (`innerrun.go:475-481`) counts that write, resets the count and respawns.
  - Result: during Ahead-Check's snapshot wait the dobby can post "driver strand is dead; respawned 3 times without progress" (`internal/dobbyengine/runnotice.go:283-284`) while the run is making progress and Run-Shed will re-call it.
  - The fix is to pass the later of the status time and the progress time to the reader, or have it read the progress record too.
- **F2 — LOW, consistency.** Locations: `internal/battenshed/innerrun.go:177`, `:182-183`; `internal/battenshed/innerrun_memory.go:78-79`, `:205`, `:207-209`.
  - These comments still say only a status-file write resets the respawn count.
  - They also say `respawnStatusTime`/`RespawnStatusTime` is "the status file's modification time". `innerrun.go:521` now stores the later of the status time and the progress time.
  - The `Call` doc at `innerrun.go:350` was updated, but these were not.

**Tool calls**

1. Grep for `refusedParentWayForward`, `.Parked` readers and row-order lists in contracts, docs and internal: needed the callers and enumerations the manifest lacked.
2. Grep for status-write / respawn-time docs, drift "merge base" docs, row mentions in `docs/overview.md`, and import allowlists: needed the doc and rule members of the affected sets.
3. Read `innerrun_memory.go` (memory fields, `RespawnCapReached`) and grep for `RespawnCap` readers: the outside reader of the respawn count was not in the manifest.
4. Grep for callers of `RespawnCapReached`: needed to confirm which time the dobby notice passes.
5. Grep for branch-point consumers in `driftwiring.go` and `driftengine`: needed every reader of the changed `pairMergeBase` result.
