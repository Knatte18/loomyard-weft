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
