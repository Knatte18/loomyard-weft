## Batch 01-runproc-view-action-role, attempt 1

Cards 1, 2 and 5 are done with the planned names and signatures.
`runproc.Remove` and `gatecli.FarmMachinesOfHub` and `fabricengine.OriginRecordsPushedAt` have no production caller yet.
`OriginRecordsPushedAt` fetches nothing and needs no installed seam, unlike `OriginRunStatus`.
The gate's comment lint wants one sentence per comment line, with no mid-sentence wrap.

Reads:
- `internal/runproc/record.go`: the role constants, Record, ChildRecord, Register, Remove and List
- `internal/gateslot/farmthrottle.go`: FarmThrottle, its On, FarmThrottlePath and ReadFarmThrottle
- `internal/gatecli/farmthrottle.go` lines 50-190: pairedFarmMachine, listPairedFarmMachines, hubFarmMachines and FarmMachinesOfHub
- `internal/fabricengine/snapshotorigin.go` lines 27-90: OriginRunStatus, OriginRecordsPushedAt and originRecordsTip

## Batch 03-hubgeom-autonomy-setter, attempt 1

Cards 3 and 4 are done with the planned names and signatures.
`hubgeom.SetAutonomy` lives in `internal/hubgeom/autonomyset.go`, and its test in `autonomyset_integration_test.go`.
`dobbyengine.GateHostOverrides` has no production caller yet.

Reads:
- `internal/hubgeom/autonomyset.go`: SetAutonomy(location, level, why, lymBinary, env, started) and its lock name
- `internal/beamcli/autonomytoggle.go` lines 38-90: reed's click verb, the caller of SetAutonomy
- `internal/dobbyengine/tasksetting.go` lines 158-182: GateHostOverride and GateHostOverrides

## Batch 06-anchor-waits-for-view-actions, attempt 1

Card 6 is done with the planned names.
A live `view-action` record's `Argv[1:]` is what `lym fabric anchor` prints as the verb it waits on, so Argv[0] must be the lym binary.
The gate's comment lint rejects a doc comment sentence wrapped mid-phrase across two lines.

Reads:
- `internal/fabriccli/anchor.go` lines 100-170: anchorDeps seams, ViewActions among them
- `internal/fabriccli/anchor.go` lines 385-485: moveAnchor: the passes wait, the view-action wait, the parent lock and EndDobbies
- `internal/fabriccli/anchordeps.go` lines 82-105: hubAnchorDeps and dobbyOwner, the owner a worktree's dobby registers under
- `internal/runproc/record.go` lines 72-205: RoleViewAction, ChildRecord, Register, Remove and List
