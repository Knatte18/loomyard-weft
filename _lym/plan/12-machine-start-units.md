# Card 12 — machine-start-units

**Create:**
- `plan:internal/machinecli#startPeerService` -> `func startPeerService(d deps, lymPath string) *startFarmServer`

**Edit:**
- `internal/machinecli#deps`
- `internal/machinecli#productionDeps`
- `internal/machinecli#startOwnUserServer`
- `internal/machinecli#startResult`
- `internal/machinecli#runStart`
- `internal/machinecli#newStartDeps`
- `internal/machinecli#TestStart_StartsTheFarmServerOnlyWhileOwnUserServingIsOn`
- `internal/machinecli/doc.go`

**Delete:**
- `internal/machinecli#spawnOwnUserServer`

**Uses:**
- `plan:lymnet/farmserve#UserUnits`
- `plan:lymnet/farmserve#StartOwnUserServer`
- `plan:lymnet/farmserve#StartPeerService`
- `plan:lymnet/testkit/farmkit#NewSystemd`
- `plan:lymnet/testkit/farmkit#Systemd.SetState`
- `plan:lymnet/farmserve#ProbeOwnUser`

**After:**
- `8-farm-process-units`
- `9-start-engine`

**Intent:** D10 and D11: once a unit exists, `lym machine start` starts its process only through it, and it starts the peer service too once a `lym peer start` started it.

`startOwnUserServer` keeps its rule of when the own-user server starts (own-user mode, serving on); it then asks the unit only on a machine whose units read `Booted`:
a unit that reads active is reported running; a unit that reads loaded is started through `systemctl --user start` once `d.probeOwnUser` (`farmserve.ProbeOwnUser`) passed, whose refusal is the outcome's failed detail with its way forward, as a spawned server's is today;
a machine not `Booted`, a unit not loaded, or a `State` call that fails falls through to `d.farmServer`, now `farmserve.StartOwnUserServer`, whose outcome reads as today.
`startPeerService` starts the peer service when the record's `PeerService` is set, by the same choice: through its unit when loaded, else through `d.peerService` (`farmserve.StartPeerService`), whose second start finds the service's lock held and exits; a record without it, as after the exception's run, starts none and reports nil.
`startResult` gains `PeerService`, its outcome, beside `FarmServer`; a failure fails nothing, as the farm server's does.
`deps` gains `units`, `probeOwnUser` and `peerService`; `productionDeps` wires them and `farmServer` to `farmserve.StartOwnUserServer`, and `spawnOwnUserServer`, which moved to farmserve, is deleted.

Test, tier0, about 0.1 s more: `newStartDeps` sets units over a temp directory with `farmkit.NewSystemd(t).Run` and a counting `peerService`.
`TestStart_StartsTheFarmServerOnlyWhileOwnUserServingIsOn` keeps its rows and adds, seeding unit states through `Systemd.SetState`: a loaded farm server unit is started through `systemctl --user start` and the spawn seam is not called; a failing probe before it fails the outcome with the probe's refusal and starts no unit; a record with `PeerService` set starts the peer service, through its unit when loaded and through the seam otherwise; a record without it starts none.

`doc.go` names the peer service and the units.

**ImpactSummary:** machine start gains one outcome and two seams; its farm-server rule is unchanged where no unit exists, and the spawn code now lives in farmserve.
