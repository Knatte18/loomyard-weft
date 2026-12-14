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
