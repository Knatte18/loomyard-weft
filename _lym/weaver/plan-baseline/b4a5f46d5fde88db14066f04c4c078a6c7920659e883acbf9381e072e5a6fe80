# Card 8 — farmlisten-run-relay

**Create:**
- `plan:internal/farmlisten#runRelay` -> `type runRelay struct`
- `plan:internal/farmlisten#hub.lease` -> `func (h *hub) lease(ctx context.Context, request farmwire.LeaseRequest, client io.Writer) (*runRelay, farmwire.LeaseAnswer, error)`
- `plan:internal/farmlisten#runRelay.start` -> `func (r *runRelay) start(request farmwire.RunRequest, tree func(io.Writer) error) error`
- `plan:internal/farmlisten#runRelay.cancel` -> `func (r *runRelay) cancel()`
- `plan:internal/farmlisten#runRelay.done` -> `func (r *runRelay) done() <-chan struct{}`
- `plan:internal/farmlisten#TestRunRelay` -> `func TestRunRelay(t *testing.T)`

**Edit:**
- `internal/farmlisten#hub`
- `internal/farmlisten#hub.serve`
- `internal/farmlisten#hub.hold`
- `internal/farmlisten#hub.drop`
- `internal/farmlisten#State`
- `internal/farmlisten/doc.go`
- `internal/farmlisten_test#TestRun`
- `internal/gatecli/doc.go`

**Uses:**
- `internal/farmlisten_test#connectFarm`
- `internal/farmlisten_test#listening`
- `internal/farmwire#Mux.Register`
- `internal/farmwire#Mux.Unregister`

**Intent:**
The listener holds one authenticated farm at a time and relays runs between gate calls and that farm (D3, D4, D14).

`hub.hold` refuses a second farm while one is held: the new connection is closed after its Hello, logged at Warn naming both machines, and the record keeps the first; today a new connection from the same machine replaces the old one, and that replacement goes.
`State` gains `Refused`, the machine and time of the last farm refused so, which `lym gate status` shows with its way forward: stop the farm server on that machine, or end the held one.
A farm that lost its connection is dropped once its Receive fails, at most the silence bound later, after which its redial is held.
`hub.serve` reads the held farm through a `farmwire.Mux`: a `FrameQueueReport` replaces the record's queue, a `FrameLeaseAnswer` goes to the waiting lease by run id, and every other control frame is dropped.
`State` gains `Queue`, the farm's last queue report, cleared when the farm drops.

`hub.lease` returns an error naming the cause, and sends nothing, when no farm is held, or when the held farm's Hello carries a protocol other than `farmwire.ProtocolVersion`; the second names both versions and the way forward, paste a fresh `lym gate farm pair` command on the farm so it runs this build's `lymfarm` (overview).
Otherwise it picks a run id unused on the connection, registers a `runRelay` for it, sends the `FrameLeaseRequest` and waits for the answer, `ctx`'s end or the farm's drop.
An ended `ctx` sends `FrameRunCancel` and returns its error; a farm dropped while the lease waits returns an error naming the lost connection, so a request queued on the farm never outlives its connection.
`runRelay.start` sends `FrameRunStart` with the request, the tree through `farmwire.NewRunWriter`, and an empty `FrameRunEnd`.
When `tree` fails it sends `FrameRunCancel` in place of the end, unregisters the run and returns the error, so the farm frees the run's slots and directory.
The relay's Mux receiver never blocks: it appends each run frame's body to the run's buffer and a goroutine of the relay drains the buffer into `client`.
A buffer holding more than `farmwire.RunBufferBytes` cancels the run: the relay sends `FrameRunCancel`, unregisters the run and ends it for the client, so one stalled gate client never stalls the connection (D3).
The farm's `FrameRunEnd` ends the relay with its result once the buffer before it drained; `runRelay.cancel` sends `FrameRunCancel`; a lost connection ends every relay with no result (D14).
The listen paragraph of `internal/gatecli/doc.go` is rewritten to match: the listener holds one farm at a time and refuses a second.

`TestRun`'s subtest `ASecondConnectionOfAMachineReplacesTheFirst` is rewritten to the new rule: a second farm connecting while one is held, of the same or another machine, is closed, the state lists the first alone and `Refused` names the second.
`TestRun` gains a row: a queue report the farm sends shows in the state record, and is gone after the farm disconnects.
`TestRunRelay` is tier0, in package `farmlisten`, over a farm end of a `net.Pipe` handshake that the test scripts.
Rows:
- a run whose client is a pipe the test never reads, sent 9 MiB of data frames, makes the farm end receive `FrameRunCancel` for its run id, while a second run's data and end frames still reach its client whole;
- a lease the farm never answers returns the lost-connection error once the test closes the farm end;
- a lease whose `ctx` the test cancels makes the farm end receive `FrameRunCancel` for its run id;
- a `start` whose `tree` function fails returns its error, and the farm end receives `FrameRunCancel` for its run id and no `FrameRunEnd`;
- a held farm whose Hello says protocol 1 gets a lease refused naming versions 1 and 2, and the farm end receives no frame.
They add about 0.5 s to one tier0 run.

**ImpactSummary:** the listener's hold rule changes from replace-per-machine to one farm at a time, so the record and `lym gate status` list at most one farm; the relay is new and has no gate caller until card 9.
