# Card 7 — peer-service-mode

**Create:**
- `plan:lymnet/farmwire#PeerServiceMode` -> `const PeerServiceMode = "peer-service"`
- `plan:lymnet/netdirs#PeerServiceLockName` -> `const PeerServiceLockName = "peer-service.lock"`
- `plan:lymnet/farmserve#PeerService` -> `type PeerService struct`
- `plan:lymnet/farmserve#RunPeerService` -> `func RunPeerService(ctx context.Context, service PeerService) error`
- `plan:lymnet/farmserve#runPeerServiceMode` -> `func runPeerServiceMode(host Host, args []string) int`
- `plan:lymnet/farmserve#peerServiceRecheck` -> `const peerServiceRecheck = time.Minute`
- `plan:lymnet/farmserve#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists` -> `func TestThePeerServiceWritesThePolicyOnceItsDirectoryExists(t *testing.T)`

**Edit:**
- `lymnet/farmserve#RunMode`
- `lymnet/farmserve#refuseUnknownMode`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`
- `pattern/PATTERN-lym-files.md`
- `lymnet/farmserve/doc.go`

**Uses:**
- `lymnet/farmwire/doc.go`
- `plan:lymnet/peerengine#SyncPolicy`
- `plan:lymnet/peerengine#HasFarmUser`

**After:**
- `2-policy-public-keys`

**Intent:** D11's peer service as a long-lived farm mode, `lym farm peer-service`, carrying D8's record-to-policy sync; discovery, offers, release carrying and the hub facts reader are peer-service-pairing's, which add them to this mode.

`farmwire.PeerServiceMode` is the mode word beside the other farm modes, since the units and `lym machine start` start it by name.
`RunMode` dispatches it to `runPeerServiceMode`, which takes no argument (any other is the usage refusal), builds a `PeerService` from `Host.Peers` and `peerengine.HasFarmUser`, and runs `RunPeerService` until SIGINT or SIGTERM, exiting 0; `refuseUnknownMode` names the form.
`PeerService` holds `Dirs`, `FarmUser func() bool` (nil means `peerengine.HasFarmUser`), `Recheck` (0 means `peerServiceRecheck`) and `After func(time.Duration) <-chan time.Time` (nil means `time.After`).
`RunPeerService` first takes `netdirs.PeerServiceLockName` in the peers directory through `filelock.TryAcquire` and holds it while it runs; a lock another service holds returns `ErrRunning`, which `runPeerServiceMode` exits with `RunningExit`, so a second start, direct or through a unit, never runs a second service.
It then calls `peerengine.SyncPolicy` at its start, on each `lymnet/internal/watch` event on the peer record's directory, never within a second of its previous sync, and every recheck period, so a policy directory a root step makes later gets the policy within a minute.
A failed sync is logged through `netlog` once per episode, its line carrying the error, whose text names its way forward, never ending the service; it ends on ctx's end.
The one-second floor after a sync waits through `After` too, so a test that injects `After` waits out no real second.
It runs as the operator's user, who owns the policy directory; on an own-user machine `SyncPolicy` reports the record as the policy and writes nothing.
The loop spawns nothing; its file joins `unboundedWaitFiles`, and the daemon-wakeups background lists it.

Bound: the service writes only the policy file the operator's own verbs write, from the operator's own record; it grants nothing the record does not.

Test, tier0, about 0.3 s: `TestThePeerServiceWritesThePolicyOnceItsDirectoryExists` approves a peer on a farm-user record whose policy directory is missing, runs `RunPeerService` with an `After` the test fires, makes the directory, fires one recheck and wants the policy file to approve the peer; a later approval made while the service runs reaches the file on the next fired recheck (the watch event's wake is a latency gain no test pins);
a second `RunPeerService` over the same `Dirs` while the first runs returns `ErrRunning` at once.

`farmserve`'s `doc.go` lists the mode, and the lym-files background's list of the peers directory's files gains `netdirs.PeerServiceLockName`.

**ImpactSummary:** One new farm mode and its exported loop; RunMode's dispatch and usage line gain it, nothing else changes.
