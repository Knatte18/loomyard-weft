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

## Batch 07-hubview-action-runner, attempt 1

Card 7 is done with the planned names; card and batch gate passed.
A new action is a row in `actionTable`; its args func gets the InboxItem and the posted form. A switch with no run slug needs its own path in `checkAction`, which requires an item of the row's kind.
`runAction` sets the flight's owner from `actionRequest.owner` and refuses through `actionRefusal` (409 closing, 422 busy); the autonomy switch can reuse `s.life.begin`, `s.flights` and the `status` template in `inbox.html`, which shows an end button for every running flight.
`static/view.js` holds a panel's refresh while a text field holds text, a select is off its first option or an answer has an added row; a new select should list its current value first.
The htmx config of the frame already swaps 409 and 422 answers.
The card gate's lint fixer rewrote comments wrapped mid-sentence: one sentence or clause per comment line.

Reads:
- `internal/hubview/actions.go`: actionTable, actionSpec, actionRequest, itemKey, checkAction, childEnv
- `internal/hubview/runaction.go`: flight, runAction, startChild, verbRefusal, recordOutcomes, actionStatus, serveAction, serveEnd
- `internal/hubview/lifecycle.go`: lifecycle: begin, check, notes
- `internal/hubview/templates/inbox.html`: the status template and each inbox kind's forms
- `internal/viewcli/actions_linux_integration_test.go`: startBuiltServer, postAction and the actions test
- `internal/viewcli/hubs.go` lines 20-80: listHubs, readHub and worktreesOf, where a Hub's seams are filled
