# Card 9 — farm-lease-socket

**Create:**
- `plan:internal/farmlisten#hub.serveSocket` -> `func (h *hub) serveSocket(ctx context.Context, listener net.Listener) error`
- `plan:internal/farmlisten#hub.serveClient` -> `func (h *hub) serveClient(ctx context.Context, conn net.Conn)`
- `plan:internal/farmlisten#hub.drainWhen` -> `func (h *hub) drainWhen(ctx context.Context, draining func() (bool, string), stop context.CancelFunc)`
- `plan:internal/gateslot#FarmLease` -> `type FarmLease struct`
- `plan:internal/gateslot#FarmRefusal` -> `type FarmRefusal struct`
- `plan:internal/gateslot#RequestFarmLease` -> `func RequestFarmLease(ctx context.Context, socket string, request farmwire.LeaseRequest) (*FarmLease, error)`
- `plan:internal/gateslot#FarmLease.Run` -> `func (l *FarmLease) Run(ctx context.Context, request farmwire.RunRequest, tree func(io.Writer) error, output io.Writer) (farmwire.RunResult, bool, error)`
- `plan:internal/gateslot#FarmLease.Answer` -> `func (l *FarmLease) Answer() farmwire.LeaseAnswer`
- `plan:internal/gateslot#FarmLease.Release` -> `func (l *FarmLease) Release() error`
- `plan:internal/gatecli#listenerDrainCause` -> `func listenerDrainCause(replaced bool, cfg gateslot.Config, bound string, boundTokenDigest string, tokenDigest string) (bool, string)`
- `plan:internal/farmlisten_test#TestSocket` -> `func TestSocket(t *testing.T)`
- `plan:internal/gatecli#TestListenerDrainCause` -> `func TestListenerDrainCause(t *testing.T)`

**Edit:**
- `internal/farmlisten#Paths`
- `internal/farmlisten#NewPaths`
- `internal/farmlisten#Options`
- `internal/farmlisten#Run`
- `internal/farmlisten#State`
- `internal/gatecli#runFarmListen`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`
- `internal/gatecli/doc.go`

**Extends:**
- `internal/farmlisten/doc.go`
- `internal/gateslot/doc.go`

**Uses:**
- `internal/farmlisten_test#connectFarm`
- `internal/farmlisten_test#startListener`
- `internal/farmlisten_test#listenerOptions`
- `internal/lymtemp#MkdirTemp`
- `internal/fswatch#Watch`
- `internal/gateslot#ConfigFiles`
- `internal/gatecli#farmTokenPath`
- `internal/gatecli#configDirs`

**Intent:**
Gate calls reach the farm only through the listener's unix socket (D4, at the path the overview reads it as), and `internal/gateslot` gains the farm lease beside the local pool lease (D14, `PATTERN-gate-slot`).

`Paths` gains `Socket`, `lymdirs.FarmListenerSocketName` in the farm directory, and `Run` serves it beside the TCP address once that is bound: it removes a socket file a dead listener left, which only the lock holder may, and listens with mode 0600.
A socket that cannot be listened on, such as a path past the 108-byte limit, is recorded in `State`'s new `SocketCause` with the way forward, a hub path short enough for the socket, and the listener goes on holding its farm; every gate call then finds no socket and runs locally, and `lym gate status` shows the cause.
So the existing `farmlisten` tests, whose `t.TempDir()` paths may pass the limit, keep their farm connection as today.
Each socket connection carries `farmwire.SocketMessage`s as JSON.
The client's first message is a lease request carrying its protocol version; `serveClient` refuses a version other than `farmwire.ProtocolVersion` with a reason naming both, so that call runs locally (D4).
It also refuses a lease while the listener drains, and passes on `hub.lease`'s refusals of no farm and of a farm of another protocol.
Otherwise it calls `hub.lease`, answers with the lease answer, and on a run message relays the request and the tree chunks the client sends to `runRelay.start`, and the relay's output back as output messages, ending with a result message or a lost message when the run ended with no result.
A client whose socket closes cancels its lease or run, and the farm ends the runner (D14).

`Options` gains `Draining`, with nil never draining, which `drainWhen` reads through `Options.DrainAfter` from one second, doubling to a named ceiling of eight seconds while it reports false (`PATTERN-daemon-wakeups`).
`Options` also gains `DrainFiles`, which `runFarmListen` sets to the hub's gate config files, `gateslot.ConfigFiles` over `configDirs`, and the token file at `farmTokenPath`.
`drainWhen` reads `DrainFiles` from the hub's options and watches each such file's directory through `fswatch.Watch`, filtered to the files' base names, so a file written in place and one replaced by a rename both wake it.
An event returns the wait to one second and reads `Draining` again, never within a second of the previous read; a directory `fswatch.Watch` refuses leaves the loop on its timer alone, and a replaced binary is seen on the timer.
`DrainAfter` is the drain loop's own wait, nil meaning `time.After`, apart from `Timing.After`, which bounds the handshake and every read's silence.
Once it reports true with a cause the listener drains: `State` records `Draining` and its cause, new leases are refused, a lease still waiting for its grant is cancelled with the drain as its reason, and a granted lease whose client has sent no run request is released with the drain as its reason, so each of those calls runs locally, and `Run` returns once no granted run is active (D4).
A run whose tree upload has not finished when the drain starts, or that is still uploading while the listener drains, counts as not started, since the farm starts no runner before the tree ends.
The listener sends its client the drain as a refusal and ends its read of that client with an error, so `runRelay.start`'s tree function fails at its next read and `start` sends `FrameRunCancel` in place of the end (card 8).
The drain never waits on that tree function or that cancel: farmwire's `Send` sets no write deadline, so a farm that stops reading while it still sends heartbeats blocks every `Send` on the connection, the tree's writes and the cancel included, and the listener's exit closes the connection under such a send.
The released lease's client, and the client of a cut upload, get the drain as a refusal from `FarmLease.Run`, before their run started.
Bound: no ungranted lease, no granted lease without a run request, and no run whose tree upload had not finished outlives the drain's start.
A run whose upload ended lasts at most its caller's deadline from that end, the timeout plus twice the grace plus the setup allowance (card 11), after which the caller releases its lease and the closed socket cancels the run.
Once an active run's runner starts, the farm also ends it by its timeout plus three times its grace: card 7's overdue end comes at the timeout plus twice the grace and waits up to one more grace before it kills.
`State` gains `ActiveRuns`, the count of runs the listener relays, written whenever it changes, so `lym gate farm pair` can tell whether a listener it replaces holds a run.
`runFarmListen` sets `Draining` to `listenerDrainCause` over `selfexec`'s watcher's `Replaced`, the hub's gate config read again, the address the listener bound, the state's `TokenSHA256` and the digest of the hub's token file read again.
`listenerDrainCause` reports a replaced binary, `gate.farm.enabled` false, a `gate.farm.listen` other than the bound address, or a token whose digest differs from the bound one, each cause naming its key or the token file in full, the keys through `configengine`'s key-name helper, and no cause otherwise.
The drain loop's file joins `unboundedWaitFiles` and gains a bullet in `PATTERN-daemon-wakeups.md`: it reads `Draining` from one second, doubling to eight seconds while the listener does not drain, an `internal/fswatch` event on the gate config or the token file wakes it, never within a second of the previous read, and it spawns nothing.
The listen paragraph of `internal/gatecli/doc.go` gains that the listener relays runs over its unix socket and drains before it exits, naming the drain causes.

`RequestFarmLease` dials the socket, sends the lease request and waits for the answer, which may sit queued on the farm; a refused answer returns a `*FarmRefusal` with its reason, and an ended `ctx` closes the socket, which cancels the request.
`FarmLease.Answer` returns the grant: slots, the farm's machine and the run's tree path.
`FarmLease.Run` sends the run request and the tree the `tree` function writes, as chunks of at most `farmwire.MaxFrameBytes`, reading the socket while it writes the tree, so a drain's refusal that arrives mid-upload closes the socket, which ends a write `tree` is blocked in, and `Run` returns that `*FarmRefusal` over the write error the close gave `tree`; it copies output messages to `output`, and returns the result with true, or false when the run ended with no result; an error from `tree` before the run started returns that error with no result, which the caller reads as a failed tree send, and a drain's release before the run started returns a `*FarmRefusal` naming the drain, which the caller reads the same way.
`FarmLease.Release` closes the socket.

`TestSocket` is tier0 and starts a listener through `startListener` with its socket in a directory from `lymtemp.MkdirTemp`, kept short for the socket path limit, and a farm the test scripts through `connectFarm`.
The connection keeps `farmwire.DefaultTiming()`, and only `DrainAfter` is a fake that fires at once.
Rows:
- a lease carrying protocol version 1 is refused naming versions 1 and 2;
- with no farm connected a lease is refused naming that;
- a granted lease's `Answer` carries the farm's tree path;
- a run's output and result reach `Run`'s writer and return, and the farm end receives the request and the whole tree;
- a client released mid-run makes the farm end receive `FrameRunCancel`;
- a lease whose `ctx` ends while the farm holds it queued makes the farm end receive `FrameRunCancel`;
- a socket file left in place before the start is replaced, and a lease over it succeeds;
- a socket directory whose path passes 108 bytes leaves `SocketCause` set while the farm still shows in the state;
- a `Draining` that turns true refuses a new lease, cancels a lease still queued, gives a granted lease with no run request the drain's `*FarmRefusal` from its `Run`, gives a granted client whose tree function blocks until the test releases it the same refusal and makes the farm end receive `FrameRunCancel` for its run, lets the active run reach its result, and then `Run` of the listener returns nil under a deadline of a minute, after which the test releases the blocked tree function;
- `ActiveRuns` in the state is 1 while a run is relayed and 0 once it ended.
It adds about 1 s to one tier0 run.
`TestListenerDrainCause` is tier0, in package `gatecli`, with rows for a replaced binary, `gate.farm.enabled` false, a changed `gate.farm.listen`, a changed token digest and none, each cause naming its key or the token file in full; it adds under 0.01 s.

**ImpactSummary:** the listener now serves a unix socket and drains on its own, and `runFarmListen` wires the drain causes; `gateslot` gains a client of that socket and a dependency on `farmwire`, which imports the standard library only.
