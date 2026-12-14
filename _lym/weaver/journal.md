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

## Batch 08-hubview-header-and-switches, attempt 1

Card 8 is done with the planned names; card and batch gate passed (tier2 and up did not run).
`startBuiltServer` now returns the state record and the server's output (`*serverLog`, safe to read while the server runs).
An action row with an empty `kind` in `actionTable` is a hub switch: no run item, owner `runproc.HubOwner`, key equal to the action name, run in the prime.
A new hubview fragment answers through `writeFragment`; `s.finish` records a flight's outcome and `refusalStatus` maps a begin refusal to its status.
The frame loads `/h/<shortname>/header` into `.hub-header`, outside the `.panel` draft hold of `static/view.js`.
The gate's comment lint rejects a comment sentence wrapped across two lines.

Reads:
- `internal/hubview/header.go`: HeaderFacts, headerPage, serveHeader, serveAutonomy and writeAutonomy
- `internal/hubview/actions.go`: actionTable, checkAction with its switch path, childEnv
- `internal/hubview/runaction.go`: flight, runAction, finish, writeFragment, refusalStatus, serveAction, serveEnd
- `internal/hubview/hub.go`: Hub and its seams, ReadHeader and SetAutonomy among them
- `internal/hubview/gateruns.go` lines 182-222: readHubGate and readFarmQueue
- `internal/viewcli/header.go`: readHeader, readDaemon, autonomySetter
- `internal/viewcli/hubs.go` lines 20-66: listHubs and readHub, where a Hub's seams are filled
- `internal/viewcli/header_linux_integration_test.go`: pollUntil and the header test, which holds a child in flight with the board write lock

## Batch 09-hubview-farm-panel, attempt 1

Card 9 is done with the planned names; card and batch gate passed (tier2 and up did not run).
A hub switch is a row with an empty kind in actionTable; onMachine marks one that takes the form field machine and keys as throttle:<machine>.
The farm listener names its connected farm by host name, not by the paired record's host-port:
the farm panel gives the queue to the only paired machine, else to the one whose SSH host matches, else shows it on a line of its own.
startBuiltServer now appends the caller's env last, so a test can name the server with LYM_STRAND_NAME.
internal/testkit/sshkit.Isolated is linux-only; the package's doc.go carries no build tag.

Reads:
- `internal/hubview/farm.go`: FarmFacts, FarmMachineRow, the farm panel, readFarmState and switchStatus
- `internal/hubview/actions.go`: actionTable, checkAction with its switch path, throttleKey and childEnv
- `internal/viewcli/hubs.go` lines 20-70: listHubs and readHub, where a Hub's seams are filled; readHub takes the state dir
- `internal/viewcli/farm_linux_integration_test.go`: pairFarmMachine through the real verbs and the farm panel test

## Batch 10-hubview-runs-owned-elsewhere, attempt 1

Card 10 is done with the planned names; card and batch gate passed (tier2 and up did not run).
InboxItem.Owner is set only for a run another machine owns, unlike HubRun.Owner, which every run carries.
A test that pushes a pair's seeded records commits them first in fabricengine.RecordsWorktreePath.
loomshed.Seed refuses an existing status, so a second drive of a seeded child builds its own shedengine.Shed over the same paths.

Reads:
- `internal/viewcli/runs.go` lines 42-150: readRuns, pushedRecords and readPushedAt
- `internal/hubview/inbox.go` lines 66-165: InboxItem, ownerRefusal and InboxItems
- `internal/hubview/actions.go` lines 259-335: checkAction with the owner refusal, and childEnv
- `internal/viewcli/hubs_test.go`: TestListHubs with the run owned elsewhere, and seedHaltedRun

## Batch 11-hubview-dev-mode, attempt 1

Card 11 is done with the planned names; the card gate passed after its commit (tier2 and up did not run).
Beyond the card's targets: `runAction` calls `lifecycle.noted()` once its child's pid is set, or the recorded note would read pid 0;
`pattern/PATTERN-daemon-wakeups.md`'s hub view bullet names open's one-second wait for a server of the other mode.
`ServerConfig.HandedChanged` takes paths only, so the `Dev` mark is asserted in `TestRun`'s dev-mode subtest, not in `TestServer`'s `DevMode`.
A test hub's shortname holds at most 6 characters.

Reads:
- `internal/hubview/run.go`: Options, Run, startingState, listenForMode, stateRecord's setters and watchServer
- `internal/hubview/dev.go`: devFiles (parse, layouts, version) and serveDevVersion
- `internal/viewcli/open.go`: openDeps, runOpen, handToServer, awaitActionsAndEnd and spawnServer
