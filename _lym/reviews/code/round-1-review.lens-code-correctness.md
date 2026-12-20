```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the hubgeom test fold. I ran each changed function and branch with one concrete case.

**Functions and branches, the case I ran, and whether it is correct**

- **`geometryHub.Build`** (`internal/hubgeom/hubtemplate_integration_test.go:33-48`): correct.
  - Base pairs `task-a` and `task-b` go through `AddPair`, which pushes them.
  - `AddPairWith(templateBeam, {Beam: true})` pushes the beam and writes the beam mark into its origin record.
  - `lymcwd.Resolve(WorktreePath(h.Location, "beam"))` resolves `&lt;hub&gt;/beam`.
  - Each `Topology.Add(beamLocation, slug, {})` forks from the clean beam HEAD.
  - `CoalescePushBothAt(added.Path, RecordsWorktreePath(h.Location, slug))` is right for a pair added from the beam. `RecordsWorktreePath` is `weftname.SiblingPath(l.HubPath, slug)` (`internal/fabricengine/weftwiring.go:21`), so it depends only on the hub and the slug.
  - Failure path: `tb.Fatalf` on `templateBuildTB` records the failure and calls `Goexit`. `templateFor` then marks the slot failed and names the key. Correct.
- **`TestSetAutonomy` ordering** (`internal/hubgeom/autonomyset_integration_test.go:33-35`): correct. `CopyRegistered` blocks on the slot mutex until the build is done, so the build never runs after `InstallReplay`. That holds whichever test triggers the build.
- **`TestBeamModes` flow** (`internal/hubgeom/beammodes_integration_test.go:79-118`):
  - A failed step 1 returns before the other steps. Correct.
  - Step 2, with step 1's files left: the beam's `beam.yaml` is replaced by `autonomy: full`, so autonomy reads full, set by the beam. The board puts the beam under `far-beam`, which has no worktree here, so the account reads unread with the info line. Correct.
  - Step 3 replaces the Bolt `beam.yaml` with `hub_max_runs: -1`. Hub and root max runs both read unread. Correct.
  - Step 4 replaces the board, the Bolt and prime-anchor `beam.yaml`, the beam's `beam.yaml`, both machine files, runprofile and the landing record. `Hub.MaxRuns` falls back to 8, since the new Bolt file has no `hub_max_runs`. The landing record is broken last, after step 1 has written it. Correct, with one leftover in step 4: see finding 1.
- **The three helpers that take the old tests' bodies** (`internal/hubgeom/beammodes_integration_test.go:131`, `:209`, `:237`): correct. `beamLocation.WorktreeName` is `"beam"`, the same value as the constant.
- **`TestGeometryOverRealHub` reed and webster step** (`internal/hubgeom/geometry_integration_test.go:51-112`): correct.
  - `task-a`, forked from the prime, gives the parent `tst:orch` from both reed and webster.
  - With `ParentWorktree` set to `"other-task"`, the parent is `tst:other-task:orch`. With it empty, both are `""`.
  - The cleanup is registered only after a successful read. It runs when the subtest ends, on a pass and on a `Fatalf`, and writes back the decoded record. `Origin` holds only scalar fields, so `origin := recorded` is a true copy.
- **Button step** on `task-b`, whose parent is `task-a` (`:115-197`): correct.
  - `task-b` is forked from the prime, so `Beam()` gives the prime's anchor.
  - With `setOrigin(task-a, branch)` the anchor is `task-a`'s, which is live.
  - With `gone-beam` the anchor is empty and the name is `gone-beam`.
  - The record overwritten with `"{"` produces the error.
- **Recreated-sibling step** on `task-b` (`:201-213`): correct. The `"{"` record is in the records sibling, since `OriginRecordPathFor` is under `RecordsWorktreePath`. `RemoveAll` deletes it, and reconcile rebuilds the sibling from the records branch. `WriteOrigin` only writes the file and never commits, so the branch still holds the record from the add, and the parent resolves to the prime's orch.
- **Lock-directory step** on `task-a` (`:215-244`): correct. The step-2 cleanup restored the record, and the lock directory exists because `WriteOrigin` → `originLockPath` → `ensureWeftLockDirAt` keeps it in place. Deleting it, then `ResolveParent`, gives the error. Reconcile heals it, and the parent is `tst:orch`.
- **`TestParentOf` rows** (`internal/hubgeom/parentof_integration_test.go:48-103`):
  - `beam-task-a` has `ParentWorktree` `beam`, which matches neither the main entry's branch nor its base name. `ParentOf` answers `beam`. The board lists no `beam` entry, so `DriverOf` answers `beam`, and the orch is `tst:beam:orch`. That row reads only `beam-task-a`'s record, so the rewrite of the beam's own record (`otherName`) does not reach it. Correct.
  - `otherName` = `beam`: the rewritten `ParentBranch` is the prime's branch, so the answer is `""`. Correct.
  - `beam-task-b` names the parent `po-removed`, which is answered as is. Correct.
  - `beam-task-c` has no parent worktree, so the answer is `""` whatever the board says. Correct.
  - Every rewrite happens before the parallel rows start.
- **`TestEngineWorktree` rows** (`internal/hubgeom/engineworktree_integration_test.go:36-73`): correct.
  - `beam`: `pairIsBeam` finds the origin mark, so the kind is beam and it reads its own file, value 3.
  - `task-b`: there is no mark, so `pairIsBeam` reads the board's beam flag and gives a beam that reads the prime's file, value 2.
  - `task-a`: a task, value 2 from the prime's file, or B when pinned.
- **`TestAutonomy` and `TestCheckAccountLetterList`**: correct. Only the fixture source changed. The rows write every beam file they read, and the extra pairs are not on the board.
- **`TestTaskSettingChain`** (`internal/hubgeom/tasksetting_integration_test.go:111-182`): correct.
  - The `Chains` group's `t.Run` returns only after its parallel subtests finish, and a failure returns before the error steps.
  - `badAnchor` is not on the board and has no record, so the walk reaches its present worktree and the unusable anchor error names the slug.
  - A failure there returns before the board is broken.
  - The unreadable board names the slug.
  - The extra template pairs appear in no chain the rows expect.

**Findings**

1. **LOW · consistency** · `internal/hubgeom/beammodes_integration_test.go:77`. The doc comment "Each step writes every source it asserts on" does not hold: later steps keep sources that step 1 set and never reset.
   - Step 1's `configengine.Set(... LayerDefault, farm enabled)` (`:140-143`) is never reset. Step 4 asserts `Hub.Farm` unread (`:285`) on a hub where the farm is now enabled, where the old test read it on a hub with the farm off.
   - Step 2's assertion that no failed-read warning is logged (`:229`) reads every step-1 file it never rewrites: the Bolt and prime-anchor `beam.yaml`, both machine files and runprofile.
   - No step passes by accident. A bad leftover can only make a later step fail, and step 4's unread farm comes from `slots: 0` (`:246`) whether or not the farm is enabled. Only the claim is wrong, and the change description repeats it.

No other wrong result, swallowed error or inconsistent failure state was found.

Tool calls:
- grep of `RecordsWorktreePath` and `WorktreePath` in `internal/fabricengine`: my context did not show whether the template build's records path depends on the acting location.

No throwaway repository was created.
