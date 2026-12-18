# Card 12 — machine-start-units

**Create:**
- `plan:internal/machinecli#startPeerService` -> `func startPeerService(d deps, lymPath string) *startFarmServer`

**Edit:**
- `internal/machinecli#deps`
- `internal/machinecli#productionDeps`
- `internal/machinecli#startOwnUserServer`
- `internal/machinecli#startResult`
- `internal/machinecli#startFarmServer`
- `internal/machinecli#runStart`
- `internal/machinecli#newStartDeps`
- `internal/machinecli#TestStart_StartsTheFarmServerOnlyWhileOwnUserServingIsOn`
- `internal/machinecli/doc.go`

**Delete:**
- `internal/machinecli#spawnOwnUserServer`
- `internal/machinecli#farmServerBound`

**Uses:**
- `plan:lymnet/farmserve#UserUnits`
- `plan:lymnet/farmserve#UnitStarts`
- `plan:lymnet/farmserve#UnitStarts.OwnUserServer`
- `plan:lymnet/farmserve#UnitStarts.PeerService`
- `plan:lymnet/farmserve#StartOutcome`
- `plan:lymnet/peerengine#RecordPeerServiceStarted`
- `plan:lymnet/testkit/farmkit#NewSystemd`
- `plan:lymnet/testkit/farmkit#Systemd.SetState`

**After:**
- `8-farm-process-units`
- `9-start-engine`

**Intent:** D10 and D11: once a unit exists, `lym machine start` starts its process only through it, and it starts the peer service too once a `lym peer start` started it.

`startOwnUserServer` keeps its rule of when the own-user server starts (own-user mode, serving on); it then calls `farmserve.UnitStarts.OwnUserServer` over `d.units`, the `lym` path and `d.stateDir`, which chooses between the unit and a direct start.
`Running` is reported running, any other success started, and an error is the outcome's failed detail with its way forward.
A server that reads `Outside` is reported running, its detail naming the pid, `kill <pid>`, and the next boot or the next `lym machine start` once that server ended; its unit stays enabled and not started.
`startPeerService` starts the peer service when the record's `PeerService` is set, through `UnitStarts.PeerService`; a service that reads `Outside` is reported running, its detail saying that the unit takes over at the next boot.
A record without `PeerService`, as after the exception's run, starts none and reports nil.
`startResult` gains `PeerService`, its outcome, beside `FarmServer`; a failure fails nothing, as the farm server's does.
The outcome type's `Detail` also says that a running process runs outside its unit.
`deps` gains `units` and `stateDir`, the state directory of the peer record, and loses `farmServer`; `productionDeps` wires them, and `spawnOwnUserServer`, which moved to farmserve, is deleted with its bound.

Test, tier0, about 0.1 s more: `newStartDeps` sets units over a temp directory with `farmkit.NewSystemd(t).Run` and `Booted` true, and a temp state directory.
The start choice has its rows in `farmserve`'s own test, so no row here spawns.
`TestStart_StartsTheFarmServerOnlyWhileOwnUserServingIsOn` keeps its rows for no mode and for serving off, and changes the others to real unit states seeded through `Systemd.SetState`:
an enabled and active farm server unit reads running and no `systemctl --user start` runs;
a loaded inactive unit with a directory in place of the server's pid file fails the outcome, fails no command and starts no unit.
It adds: a record with `PeerService` set by `peerengine.RecordPeerServiceStarted` starts the peer service's loaded unit through `systemctl --user start` and reports started; a record without it reports no peer service.
The row that reported a fresh server start moves to `farmserve`'s test, which covers the direct start and the unit start.

`doc.go` names the peer service and the units.

**ImpactSummary:** machine start gains one outcome, takes two seams and drops the spawn seam; its farm-server rule is unchanged where no unit exists, and the spawn code now lives in farmserve.
