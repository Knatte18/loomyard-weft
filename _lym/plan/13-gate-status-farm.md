# Card 13 — gate-status-farm

**Create:**
- `plan:internal/gatecli#TestFarmStatusShowsHostsAndDownReason` -> `func TestFarmStatusShowsHostsAndDownReason(t *testing.T)`

**Edit:**
- `internal/gatecli#farmStatus`
- `internal/gatecli#runStatus`
- `internal/gatecli#statusCmd`
- `internal/gatecli#farmStatusDoc`
- `internal/gatecli#TestFarmStatusReadsALiveListenerByItsLock`
- `docs/overview.md`
- `internal/gatecli/doc.go`

**Uses:**
- `internal/gatecli#waitFarmStatus`

**Intent:**
D18: `lym gate status` names each held slot's host and shows the farm.

`runStatus` adds `host`, this machine's name through `machinename.Name()`, to each held local slot, and lists this worktree's live wait records with their `host`, the farm's machine for a call queued on the farm (D14).
`farmStatus` adds to the farm object `up` and, when not up, `reason`, each with its next step:
- the bind cause, which already names `lym gate farm pair`;
- the socket cause, which names a shorter hub path;
- no live listener, which the next gate call in the hub starts;
- no farm connected, which starts when the farm machine's shortcut starts its server;
- the listener draining with its cause, after which a later call starts a new listener.
A refused second farm shows as `refused` with its machine and the way forward card 8 names.
An up farm adds its `slots`, its `holders` from the queue report, each with `host` (the farm's machine), worktree, tier, start and expected seconds, and `queue`, the count of requests queued.
`statusCmd`'s Long names the new keys, and the status passages of `internal/gatecli/doc.go` are rewritten to list them: each held slot's `host`, the waits, and the farm's `up`, `reason`, `slots`, `holders`, `queue` and `refused`.
`docs/overview.md` follows the farm's new parts where its lines describe them: `lymfarm`'s two modes, `lym gate report` split by host, farmwire's run messages, farmserve's runs and RAM root, and the listener's one farm, relay and socket.

`TestFarmStatusReadsALiveListenerByItsLock` gains rows: a record with no live lock is not up with the no-listener reason; a record with a bind cause is not up with it; a live record with no farm is not up with the no-farm reason; a draining record names its cause; a record with a socket cause names it; a record with a refused farm shows it; a record with a queue report lists its holder with the farm's host and the queue count.
They add about 0.05 s to one tier0 run.
`farmStatusDoc` gains `up`, `reason`, `holders`, `queue` and `refused`.
`TestFarmStatusShowsHostsAndDownReason` is tier1, in `farmrun_integration_linux_test.go`; the bind cause it leaves to `TestFarmListenAuthenticatesTheFarm`, which already asserts it.
With a run held on the farm, `lym gate status` lists a farm holder with the farm's host, a slot the test holds on the hub's local pool with this machine's host, and a call waiting on the farm with the farm's host among the waits; after the farm's process is killed, it shows the farm down with the no-farm reason.

**ImpactSummary:** additive keys in `lym gate status` output and prose in `docs/overview.md`; no existing key changes.
