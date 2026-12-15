```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff through the code-correctness lens. Every changed function and branch was run on a concrete input. One MEDIUM finding.

**Function and branch list**

- `runprofile.Profiles.TaskProfile`: correct for each case I ran.
  - A named profile is returned as given.
  - A discussed task on arras, with `light` holding an arras block, gets `light`.
  - A discussed task on darn, where `light` has no darn block, falls back to `Default`.
  - With no `light` profile on the hub, `Block` on the nil map returns `held=false, nil` (`runprofile.go:169-177`), so the fallback to `Default` works.
  - A `Block` error when the block sits under a recipe's former name is passed back up.
- `battencli.prepareRunSettings`: correct.
  - A discussed tapestry task gets light's block.
  - An empty name from `TaskProfile` leaves the task's settings standing alone.
  - An error is wrapped in `ErrInvalidRunSettings`.
- `battencli.firstSessionKindAndModel` and the `wire.go` RunSettings closure: correct. `Discussed` is passed through.
- `beamcli.driverRunMatcher`: correct. A named profile still returns early, and an unnamed discussed task resolves to `light`, which is not `driver`.
- `orchcli.profileRunSettings`: an error returns `nil, err` and an empty name returns `nil, nil`. Correct for one task at one moment, but wrong across a running run (finding 1).
- `loomcli.writeRunUsage`: correct.
  - If `Load` fails, the record keeps the entry's own profile and logs a warning.
  - If `TaskProfile` fails, `profile` is reset to `entry.Profile`.
  - On success, the resolved name is used.
- `loomcli.runUsageRecord`: correct. A found entry records the profile passed in; an absent entry records only the recipe.
- `boardengine.checkArrasReleases`: correct for each case I ran.
  - An undiscussed arras task being released is refused.
  - A task under an arras default recipe is refused.
  - A discussed task with its record file is allowed.
  - A darn task is allowed.
  - Reopening a done discussed arras part is allowed.
  - Changing the recipe of an already-released task is not a release, so the run-start guard catches it instead.
  - A raddle filing with `ReleaseParts` writes each record file and sets the flag inside the same critical section before the check (`raddlefile.go:206-214`), so it passes.
  - A merge that upserts a removed entry again keeps its flag, and its file is still present when the check runs.
- `raddleparser.sketchProfiles`: correct for each case I ran.
  - Filing returns nil. The only filing context, `loomshed/raddlefile.go:445`, sets `Filing: true`, so its empty `SketchProfile` is never read.
  - A light darn part passes; a solid darn part gives `profile-not-allowed`.
  - A solid arras part with "crosses the tenting boundary" passes; with no boundary it gives `profile-boundary-unnamed`.
  - An arras part on `wide` gives `profile-not-allowed`. On `ghost` it gives both `profile-not-allowed` and `profile-unknown`.
  - An arras part with no `not four darns:` gives `arras-unreasoned`.
  - A tapestry part is skipped.
- `boundaryPattern`: correct.
  - It matches "crosses the broker boundary", with or without a trailing ".", and "crosses the tenting, broker and farm boundary".
  - It does not match "crosses the boundary", "crosses the  boundary" (two spaces) or "crosses the broker boundaries".
- `arrasReasonPattern`: correct. It matches "not four darns: x", and an empty "not four darns:" fails.
- `storedRecordStartRefusal`, `noStoredRecordStartRefusal` and the `recordSeedDeps` ReadSeed recipe: correct. Each only swaps tapestry for motif, and `motif` is a valid board and seed recipe (`shedrun/seed.go:81`, `battencli/wire.go:529`).

**Findings**

1. **MEDIUM, class design.** Location: `internal/orchcli/rolerequests.go:152`, and `TaskProfile`'s discussed branch in `internal/runprofile/runprofile.go`.
   - **Summary:** a tapestry or motif task with no profile changes its resolved profile in the middle of its run, and the orch's role requests then read settings the run was not seeded with.
   - **How it happens:**
     1. Seed-Child seeds such a task with its recipe default, `solid` (`runprofile/template.yaml:24-27`).
     2. Discussion approval later copies the record to the board through `copyRecordToBoard` → `deps.storeRecord` (`loomcli/decision.go:787`).
     3. `StoreDecisionRecord` sets `Discussed=true` (`boardengine/decision.go:71`).
     4. From then on, `releasedRunSettings` → `profileRunSettings` resolves the still-running task to `light`.
     5. `releasedRunTurnsOn` (`orchcli/rolerequests.go:163-172`) then judges role requests against light's block, not the solid block the pair's config layers hold.
   - **Effect:** a role key that solid turns on and light does not is reported off while the run still needs it.
   - **Suggested fix:** resolve the discussed fallback only for runs not yet seeded. For example, `profileRunSettings` keeps `Default` when `task.Status` is non-nil, since a pair is live then. Or have the orch read the seeded profile, not re-resolve it from the board.

Tool calls:
1. `Profiles.Block`, every `raddleparser.BoardContext{` constructor, the orchcli `.profile` readers and the `storeRecord` call sites: none of these were in the manifest. I needed to know what `Block` does on a missing `light`, whether other contexts leave `SketchProfile` empty, and whether `discussed` can flip while a run is going.
2. The filing `BoardContext` in `loomshed/raddlefile.go`, orchcli's `releasedRunSettingsAt`/`releasedRunTurnsOn`, and `loomcli/decision.go` around `copyRecordToBoard`: needed to confirm the filing context skips the new checks, and to confirm the trigger and effect of finding 1.

I created no throwaway repository.
