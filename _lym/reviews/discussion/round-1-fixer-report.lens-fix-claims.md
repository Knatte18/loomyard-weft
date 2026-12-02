```yaml
lens: fix-claims
outcome: reported
```

## fix-claims report

I checked the claims the fix added or rewrote in `_lym/discussion/decision-record.md` against the code at HEAD. Nearly all of them hold; two need tightening.

**Claims that hold:**
- `snapshotConfig` covers local files of registered modules only. `LocalFile` sits under `ScratchDir` (`.lym/config`), outside `ConfigDir` (`_lym/config`), at `internal/configengine/layers.go:117-118`.
- `snapshotBoardConfig` covers every file of the board's config dir.
- `ReconcileHubWideAt` never deletes an emptied file.
- `MoveKeys` judges per entry.
- The commit lists are built from the results at `walk.go:267-276` and `394-404`.
- `checkProfiles` is the profiles module's `CheckLoad` (`configreg.go:174`).
- The seed reaches `PrepareRunSettings` and `LayerRunSettings` through `battencli/wire.go:1660` into `battencli/runsettings.go` `prepareRunSettings`.
- The single-pair reconcile reaches `ReconcileAll` through `reconcileWorktree` (`walk.go:380`).
- `TestPartsPlanTable` exists, and the named loomengine tests are tier0.
- A scalar and a flat name in one file both move once flat names keep their flat name through the cross-module pass.

**Findings:**

- **LOW.** Constraints, "The new modules' hub base files" bullet: "A clone and `lym fabric reconcile` seed nothing, so the file the pass creates is the only one they write."
  - Summary: as written this is false. Without `SeedDefaults`, `ReconcileHubWideAt` still writes absent hub-wide modules' files as the header-only base. Clone also runs `ReconcileAll` on the prime worktree.
  - Evidence: the `ReconcileHubWideAt` doc ("Otherwise an absent file starts as the header-only base"; "An absent per-worktree default is seeded only under opts.SeedDefaults") and `internal/fabriccli/clone.go:122`.
  - The claim holds only for the per-worktree `jacquard` and `motif` hub base files, so it should say "seed no per-worktree module's hub file".

- **LOW.** Acceptance criteria, the bullet "Tier0 rows of `loomengine`'s `TestLoadConfig_Loads` and `TestLoadConfig_Refuses` …: a worktree-layer `loom.yaml` … loads with a warning naming `lym config reconcile --apply`".
  - Summary: the named test cannot hold that row as it stands.
  - Evidence: `internal/loomengine/config_test.go` captures no log output (no match for warn, slog or "keys the template lacks"). Its header says each test seeds a bare temp dir holding only `_lym/config/loom.yaml`, with no board dir. In that stack, `loom.yaml` is the strict base rather than a worktree layer over a hub base.
  - The criterion should say the row adds log capture and a board-dir base, or point at a test that already has both.

Tool calls made:
1. One Bash call reading `configengine` `LocalFile`, `ConfigDir` and `ConfigFile`; `configreg.go:170-176`; `battencli/wire.go:1655-1668`; `battencli/runsettings.go:25-55`; the `partsplan_test.go` test names; `walk.go:360-382`; and a grep of `loomengine/config_test.go` for log capture. My context lacked the local-file path, the seed's call chain, the `TestPartsPlanTable` name and that test's log handling.

I created no throwaway repository.
