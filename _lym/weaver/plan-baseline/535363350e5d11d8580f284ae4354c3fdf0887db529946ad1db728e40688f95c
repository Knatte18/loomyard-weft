# Card 3 — the autonomy setter moves into hubgeom

**Create:**
- `plan:internal/hubgeom#SetAutonomy` -> `func SetAutonomy(location *lymcwd.Location, level dobbyengine.AutonomyLevel, why string, lymBinary func() (string, error), env []string, started func(pid int)) error`
- `plan:internal/hubgeom#autonomySetLockName` -> `const autonomySetLockName = "autonomy-set.lock"`
- `plan:internal/hubgeom_test#TestSetAutonomy_WritesTheLevelOfTheBeamItRunsIn` -> `func TestSetAutonomy_WritesTheLevelOfTheBeamItRunsIn(t *testing.T)`

**Delete:**
- `internal/beamcli#setAutonomy`
- `internal/beamcli#autonomySetLockName`
- `internal/beamcli/autonomytoggle_integration_test.go`

**Edit:**
- `internal/beamcli#autonomySetCmd`
- `internal/hubgeom/doc.go`

**Uses:**
- `internal/beamcli#autonomySetWhy`
- `internal/beamcli/doc.go`

**Intent:**
The autonomy buttons' locked setter moves from `internal/beamcli/autonomytoggle.go` into `internal/hubgeom`, where reed's verb and the hub view both call it (D10).

- `hubgeom.SetAutonomy` is `beamcli.setAutonomy` with three changes.
  It takes the worktree `location` its caller resolved, never a directory it resolves through `lymcwd` itself.
  It takes the `--why` text from its caller in place of the constant `autonomySetWhy`.
  It starts its `lym config beam --set autonomy=<level> --why <why>` child with `Start`, hands the child's pid to `started` (skipped when nil) once the child runs, and then waits on it, so a caller can name the pid of a write that hangs.
  The per-worktree lock (`autonomySetLockName` under `lock.TrackedLockPath(location.AnchorPath(), …)`), the no-write on the level already read, the read-back and the local-override refusal stay as they are, with their way-forward texts.
  It returns only the error; the worktree's name and hub path are the caller's `location.WorktreeName` and `location.HubPath`.
  The key's display name in its messages comes from `configengine.KeyName(beamsetting.Module, beamsetting.AutonomyKey)`, since `beamcli`'s `autonomyName` is not reachable from hubgeom.
  Its spawn is logged through `internal/logger` as the old one was, and the child's binary comes from `lymBinary`, which callers pass as `selfexec.LymBinary`.
- `autonomySetCmd` resolves the clicked worktree with `lymcwd.ResolveWorktree(dir)`, keeping the old refusal text for a directory that is no lym worktree, then calls `hubgeom.SetAutonomy(location, level, autonomySetWhy, selfexec.LymBinary, nil, nil)`.
  It still asks for `reedengine.RequestBarRefresh(location.HubPath)` and shows the outcome on the bar.
- `doc.go` of `internal/hubgeom` says the tellers spawn nothing; it gains `SetAutonomy` beside the reconcile and `DobbyStart` as the package's spawns, its one `lym config` child waited on.
- The two callers of `setAutonomy` are `autonomySetCmd` and the test file this card deletes; `grep -rn "setAutonomy(" internal` finds no other.

Test: `internal/beamcli/autonomytoggle_integration_test.go` holds one test, `TestSetAutonomy_WritesTheLevelOfTheBeamItRunsIn`, which moves whole to `hubgeom_test` under the same name (tier1).
It resolves the beam's location with `lymcwd.ResolveWorktree` and calls `hubgeom.SetAutonomy` with the why `"a test"`; every check it held stays.
It gains one check: each click that writes hands `started` a pid above zero, and the click on the level already set calls `started` never.

**ImpactSummary:** The setter and its lock name move from beamcli to hubgeom; beamcli's one verb and the one test follow; reed's click behaves as before.

**Commit:** 3: hubgeom: own the autonomy setter reed's buttons and the hub view share
