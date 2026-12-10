```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I traced each function and branch the diff adds or changes with concrete inputs and checked the result.

**Functions and branches traced**

- `boardengine.planOwnerWrite`: four inputs checked.
  - New project with `Beam`+`RootDriven` gets the mark and no owner, and is written. Correct.
  - Existing self-driven beam re-requested with `RootDriven` keeps its false mark and gets the owner. Correct.
  - `Takeover` over a root-driven beam records the owner and clears the mark. Correct.
  - Replace sweep over a root-driven beam with an empty owner leaves it alone. Correct.
- `boardengine.settleOwnerWrite`, root-driven branch: three cases checked.
  - Prime owner equal to `req.Machine` is recorded. Correct.
  - Prime owner empty falls back to `req.Machine`. Correct.
  - Prime owner recorded under a former name of this machine (`ReadsAsHere`, but a different string): the beam is put in `lost`. Not correct; see finding 3.
- `beamcli.createSteps`, `recorded` / `result.RootDriven`: four cases checked. All correct.
  - Absent beam: `RootDriven` true, write.
  - Root-driven beam with a colour: skip.
  - Self-driven beam owned here with a colour: skip, `RootDriven` false.
  - Self-driven beam with no colour: write, mark stays false.
- `adoptcli.movingParent`, four cases.
  - Task under root-driven R under the prime returns "". Correct.
  - Task under R inside self-driven S returns S. Correct.
  - A done R breaks the walk. Correct.
  - A `ParentOf` error mid-walk is returned. Correct.
- `adoptcli.movedRuns` + `refuseStandingMove`, `lym adopt R` where R is root-driven, before the write: a task under R reads mover "", so it is left out of the pre-write list. Not correct; see finding 2. After the write (`takeOverRuns` on re-read owners) the task is included. Correct.
- `adoptcli.projectOf`: under `lym adopt root`, both R's pawl run and R's task map to "root". Correct.
- `adoptcli.namedEntries --all`: root-driven beams are skipped. Correct.
- `DobbyParents.DriverOf`: with a nil map it returns `Of`; with a chain R→R2→S it returns S; an error mid-walk is returned. Correct.
- `battencli.battenRunsWhere`, `dobbyParentRuns`, `HubSlots`, `dobbyRunViews`: a run under R counts as the prime dobby's own and as "other" for S's dobby, so there is no double count. A board read failure now fails `dobbyParentRuns`, which is acceptable. Correct.
- `battencli.readTaskPlacement`: driver comes from `DriverOf`; the owner via `Effective` passes R up to the prime owner. Correct.
- `battencli.pairsUnderForeignBeams` with a nil map: the driver is discarded and only the owner is used. Correct.
- `battencli.laneBeam`: a root-driven project goes to `DrivingBeam`; a plain project inside R goes to the prime. Correct.
- `battencli.MachineLandings` with a nil map: `keep` is always true. Correct.
- `boardengine.DrivingBeam` / `RootDrivenBeams`:
  - Nested, done and cyclic project links all terminate. In the cycle case `ParentBeam` returns "".
  - A done root-driven beam is excluded. Correct.
- `boardengine.DrivenText` / `beamSuffix` / `RenderCompact` driven column / `outputGetTask` "driven": non-beam gives "", the column is omitted when there is no beam, and a nil task writes no key. Correct.
- `normalizeTask` / `EndBeam` / the replay field: the mark is cleared on a non-beam and on the end of a beam. Correct.
- Upsert with `root_driven`: not in `upsertAllowedKeys`, so it is refused. Correct.
- `beamcli.drivenBeams`: for the prime geom (`Slug` ""), R under the prime with its pair present is listed, R inside S is not, and a `fileExists` error is returned. Correct.
- `beamcli.hubLandSeams`: now wired for the prime too, and `landBeams` leaves out the prime's own slug. Correct.
- `dobbyengine.landBeams`:
  - A nil `CanLand` does nothing.
  - A `DrivenBeams` error logs and still lands the own beam.
  - A `landBeam` error aborts the rest of the tick, as before.
  - Correct.
- `dobbyengine.dropDrivenLands`:
  - A `ReadState` error is ignored and retried next tick.
  - A stale entry is dropped.
  - Correct.
- `dobbyengine.landBeam` / `landStepOf` / `setLandStep` / `recordLand` / `postLandNotice`:
  - For the own slug, the episode stays in `State.Land`.
  - For a driven slug, the episode sits in the map: a nil step deletes the entry, and a nil map is allocated.
  - `EpisodeSet.Fail(key, …)` / `Recover(key, …)` match the logger API (`internal/logger/episode.go:51,67`).
  - Correct.
- `dobbyengine.OwnedWorktrees`: a root-driven, not-elsewhere beam is excluded. Correct.
- `hubgeom.DriverOf`: an empty parent returns early without reading the board, a board read error is wrapped, and a `ParentOf` error in the walk is returned. Correct.
- `hubgeom.RootDriven`: a done beam reads false. Correct.
- `hubgeom.beamPair`: `RootDriven` comes from `owners.Entries` without a Done filter. Harmless, because only open local pairs reach it.
- `orchcli.beamUpRefusal` / `readBeamFacts`: root-driven is checked before elsewhere. `archiveBeforeOwnerRefusal` with elsewhere false passes the error through. Correct.
- `orchroute.moduleOfRun`: uses `DriverOf`. Correct.
- `loomcli.pawlDeps`:
  - The Beam-Up skip is correct, and `DobbyLive` / `landingDobbyWorktree` read the driver. Correct.
  - `StopDobby` / `StartDobby` become no-ops for a root-driven beam. Not correct; see finding 1.

**Findings**

1. **MEDIUM** · `design` · `internal/loomcli/pawlwiring.go:130-150`. For a root-driven beam, Beam-Await's `StopDobby` and `StartDobby` do nothing, while `DobbyLive` reads the driving dobby.
   - `landChecks` stops "the beam's dobby so it starts no new member" before the re-check (`internal/pawlengine/beamawait.go:441`). For a root-driven beam, the dobby that actually starts members (the driver) is never stopped. Keeping members out during the landing re-check now rests only on the ready-flag fork refusal.
   - The interrupted-landing path (`beamawait.go:224`) and `refuse` (`beamawait.go:471`) post "its dobby restarted" after a no-op, whatever the driver's real state.
   - `noticeDownDobby` (`beamawait.go:250`) can see the driver down and post a notice, yet `StartDobby` never brings that driver back.
   - Either all three seams target the driver worktree (`landingDobbyWorktree`), or the skip of stop/start needs a stated, matching reason.
   - Evidence: `internal/loomcli/pawlwiring.go:136-160` and `internal/pawlengine/beamawait.go:224,250,441,471`.

2. **LOW** · `design` · `internal/adoptcli/foreground.go:74-82` with `internal/adoptcli/adopt.go:287-300`. `lym adopt <root-driven beam>` runs `movedRuns` on the owners read before the write, where the beam still carries `RootDriven`.
   - `movingParent` therefore walks a member task past the beam to "" (the prime). The task is missing from `local`, so `refuseStandingMove` never checks a standing anchor change on the beam's member runs.
   - After the write, `takeOverRuns` re-reads owners, includes those runs and takes them over. A move the pre-check should have refused goes unchecked.
   - Evidence: `adopt.go:335-345` (the walk past `RootDriven`) and `foreground.go:74-83` (the pre-write read feeding `refuseStandingMove`).

3. **LOW** · `design` · `internal/boardengine/ownerplan.go:177-188`. `settleOwnerWrite` records a root-driven beam only when its effective owner equals `req.Machine` as a plain string.
   - A prime owner recorded under a former name of this machine reads as here through the registry, yet it fails `standing == req.Machine`. `lym beam create` then reports its owner write lost.
   - Before the change, a new beam's own recorded owner was exactly `req.Machine`, so this exposure is new for create. The claim path shares the same comparison.
   - Evidence: `ownerplan.go:180-192`, and `owners.go:221` for `OwnedElsewhere`/`ReadsAsHere`.

**Tool calls**

1. Grep of pawlengine `StartDobby`/`DobbyLive`/`StopDobby`, the `beam_color` guard and `CanLand` users. Needed to see where the pawl seams the diff changes are used; my context lacked that.
2. Read of `internal/pawlengine/beamawait.go:205-265` and `425-485`. Needed to see what `StopDobby`/`StartDobby`/`DobbyLive` drive; it was not in my context.
3. Grep of the upsert unknown-field guard and the `logger.EpisodeSet` API. Needed to confirm `root_driven` is refused and that the new `EpisodeSet` call signatures match.
4. Read of `internal/boardengine/store.go:585-600` (`upsertAllowedKeys`). Needed to confirm how output-only keys are refused.

I created no throwaway repository.
