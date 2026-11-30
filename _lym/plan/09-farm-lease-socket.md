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
- `plan:internal/gatecli#listenerDrainCause` -> `func listenerDrainCause(replaced bool, cfg gateslot.Config, bound string) (bool, string)`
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

**Extends:**
- `internal/farmlisten/doc.go`
- `internal/gateslot/doc.go`

**Uses:**
- `internal/farmlisten_test#connectFarm`
- `internal/farmlisten_test#startListener`
- `internal/farmlisten_test#listenerOptions`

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

`Options` gains `Draining`, read once a second by `drainWhen` through `Timing.After`, never faster (`PATTERN-daemon-wakeups`), with nil never draining.
Once it reports true with a cause the listener drains: `State` records `Draining` and its cause, new leases are refused, a lease still waiting for its grant is cancelled with the drain as its reason, so its call runs locally, and `Run` returns once no granted run is active (D4).
Bound: a drain lasts at most the longest active run's timeout, since the farm ends each run at its own deadline and no ungranted lease outlives the drain's start.
`runFarmListen` sets `Draining` to `listenerDrainCause` over `selfexec`'s watcher's `Replaced`, the hub's gate config read again, and the address the listener bound.
`listenerDrainCause` reports a replaced binary, `gate.farm.enabled` false, or a `gate.farm.listen` other than the bound address, each cause naming its key in full through `configengine`'s key-name helper, and no cause otherwise.
The drain loop's file joins `unboundedWaitFiles` and gains a bullet in `PATTERN-daemon-wakeups.md`.

`RequestFarmLease` dials the socket, sends the lease request and waits for the answer, which may sit queued on the farm; a refused answer returns a `*FarmRefusal` with its reason, and an ended `ctx` closes the socket, which cancels the request.
`FarmLease.Answer` returns the grant: slots, the farm's machine and the run's tree path.
`FarmLease.Run` sends the run request and the tree the `tree` function writes, as chunks of at most `farmwire.MaxFrameBytes`, copies output messages to `output`, and returns the result with true, or false when the run ended with no result; an error from `tree` before the run started returns that error with no result, which the caller reads as a failed tree send.
`FarmLease.Release` closes the socket.

`TestSocket` is tier0 and starts a listener through `startListener` with a socket path under the system temp root, kept short for the socket path limit, and a farm the test scripts through `connectFarm`, with a `Timing` whose `After` fires at once.
Rows:
- a lease carrying protocol version 1 is refused naming versions 1 and 2;
- with no farm connected a lease is refused naming that;
- a granted lease's `Answer` carries the farm's tree path;
- a run's output and result reach `Run`'s writer and return, and the farm end receives the request and the whole tree;
- a client released mid-run makes the farm end receive `FrameRunCancel`;
- a lease whose `ctx` ends while the farm holds it queued makes the farm end receive `FrameRunCancel`;
- a socket file left in place before the start is replaced, and a lease over it succeeds;
- a socket directory whose path passes 108 bytes leaves `SocketCause` set while the farm still shows in the state;
- a `Draining` that turns true refuses a new lease, cancels a lease still queued, lets the active run reach its result, and then `Run` returns nil.
It adds about 1 s to one tier0 run.
`TestListenerDrainCause` is tier0, in package `gatecli`, with rows for a replaced binary, `gate.farm.enabled` false, a changed `gate.farm.listen` and none, each cause naming its key in full; it adds under 0.01 s.

**ImpactSummary:** the listener now serves a unix socket and drains on its own, and `runFarmListen` wires the drain causes; `gateslot` gains a client of that socket and a dependency on `farmwire`, which imports the standard library only.
