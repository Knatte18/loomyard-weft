# Card 7 — farmserve-runs

**Create:**
- `plan:internal/farmserve#scheduler` -> `type scheduler struct`
- `plan:internal/farmserve#newScheduler` -> `func newScheduler(slots int, freeMB func() (int64, error), now func() time.Time) *scheduler`
- `plan:internal/farmserve#scheduler.request` -> `func (s *scheduler) request(caller string, request farmwire.LeaseRequest, answer func(farmwire.LeaseAnswer))`
- `plan:internal/farmserve#scheduler.cancel` -> `func (s *scheduler) cancel(caller string, runID uint32)`
- `plan:internal/farmserve#scheduler.release` -> `func (s *scheduler) release(caller string, runID uint32)`
- `plan:internal/farmserve#scheduler.report` -> `func (s *scheduler) report() farmwire.QueueReport`
- `plan:internal/farmserve#runSession` -> `type runSession struct`
- `plan:internal/farmserve#runSession.run` -> `func (s *runSession) run(ctx context.Context, request farmwire.RunRequest, tree io.Reader) (farmwire.RunResult, bool)`
- `plan:internal/farmserve#TestScheduler` -> `func TestScheduler(t *testing.T)`
- `internal/farmserve/runsession_integration_linux_test.go`

**Edit:**
- `internal/farmserve#Options`
- `internal/farmserve#Run`
- `internal/farmserve#dialer`
- `internal/farmserve#dialer.serve`
- `cmd/lymfarm#serve`
- `cmd/lym#testOnlyCodeAllowed`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`

**Extends:**
- `internal/farmserve/doc.go`

**Uses:**
- `internal/gitrepo#Repo.InitEmpty`
- `internal/farmwire#NewRunWriter`
- `internal/farmwire#Mux.Register`
- `internal/farmwire#Mux.Unregister`
- `internal/testkit/lymbin#BuildFarm`

**Intent:**
The farm side of a tier run: D14's lease and queue, D10's tree and free-space check, and D12's runner start and end.

`Run` makes one `scheduler` over `Options.Slots` and the RAM root's `freeMB`, shared by every pairing's dial loop, so the farm's slot count holds across hubs.
`scheduler.request` queues a request by its priority (lock holder, implementer, other), then by arrival, and clamps a slot count above the farm's, or of 0, to every slot (D14).
It grants the head of the queue once enough slots are free; before a grant it checks the RAM root's free space against 4096 MB, a named constant, and answers busy, not granted, while it is short (D10; D13's trim belongs to another part).
A server with no RAM root, card 5's failed mount, gives a `freeMB` that fails, and the scheduler refuses each request naming the root and its way forward.
`cancel` drops a queued request, or releases a granted one, and a grant that reaches a request already cancelled is released at once (D14).
`release` frees a granted run's slots and grants the next.
`report` returns the queue report: slots, holders with their starts and expected seconds, and queued requests.
The dialer sends `FrameQueueReport` with the report on connect and whenever the scheduler's holders or queue change.

`dialer.serve` reads the connection through a `farmwire.Mux`.
A `FrameLeaseRequest` goes to the scheduler, whose answer goes back as `FrameLeaseAnswer` with the farm's machine name and, once granted, a new run directory from `ramRoot.newRun` whose `tree` path it carries.
A `FrameRunStart` for a granted run registers the run on the Mux and starts a `runSession`: the run's data frames are the tree's tar stream, ended by an empty `FrameRunEnd`.
`runSession.run` unpacks the tar into `tree`, refusing an entry whose path leaves it; runs `gitrepo.InitEmpty` there with the request's exclude patterns; then starts `Options.RunnerBinary run <run directory>`, logged and waited on (`PATTERN-child-processes`), in a process group of its own, with the request on its stdin held open, its stdout to `farmwire.NewRunWriter`, and file descriptor 3 a pipe it reads the result from.
A refused entry, a failed `InitEmpty` and a runner that does not start each log their cause at Warn and end the run with an empty `FrameRunEnd`, no verdict, so the caller reruns locally (overview, D17).
While the runner runs it reads `freeMB` once a second through `Options.After` and sets the result's low-free-space flag once it falls under 256 MB (D12).
When the runner exits it sends the result as the body of `FrameRunEnd`, or an empty `FrameRunEnd` when no result came, which the caller takes as no verdict (D17).
A `FrameRunCancel`, a run whose runner outlives its timeout plus twice the grace, or a lost connection closes the runner's stdin, waits up to the grace, then kills its process group; the session waits for the runner, removes the run directory, unregisters the run and only then releases its slots (D10, D12).
The end through the run's PID namespace is farm-runner-namespaces'; until then the process group is the bound, and a process a test detached from it escapes it.
A lost connection cancels every run and queued request of that caller.

`Options` gains `RunnerBinary`, which `cmd/lymfarm`'s serve sets to its own executable.
The Mux makes `farmwire.Mux.Register` reachable from a `main`, so its `testOnlyCodeAllowed` entry, which names this task, is removed.
The free-space sampler's file joins `unboundedWaitFiles`, and `PATTERN-daemon-wakeups.md`'s list of loops gains a bullet for it: it wakes once a second only while a run is active.

`TestScheduler` is tier0, in package `farmserve`, over a fake `freeMB` and clock, and records each answer.
Rows: two requests of one slot on a one-slot farm grant the first and grant the second only after `release`; a lock holder's request arriving after an other's queued one is granted first; a request for 0 or 5 slots on a two-slot farm is granted two; free space at 4000 MB answers busy and grants nothing; a `freeMB` that fails refuses naming the root; a request cancelled while queued is never granted; cancelling a granted run frees its slots for the next; `report` lists the holder with its start and expected seconds and the queued count.
It adds about 0.05 s to one tier0 run.

`runsession_integration_linux_test.go` is tier1, in package `farmserve`, and drives `runSession.run` with a run directory under `t.TempDir()`, the built `lymfarm` from `lymbin.BuildFarm` as runner binary, a fake `freeMB`, a fake `After` that fires at once, and a short timeout and grace in the request.
Rows:
- a tar whose entry names `../escape` ends with no result, starts no runner and writes nothing outside `tree`;
- a request whose command is `sleep 600` past its timeout plus twice the grace ends with no result, its runner's process group gone and the run directory removed;
- a `freeMB` reading 100 MB gives a result with the low-free-space flag;
- a passing `true` command gives its result, and the run directory is gone once `run` returns;
- a context cancelled mid-run, as a `FrameRunCancel` cancels it, ends the runner within the grace and returns no result.

**ImpactSummary:** `dialer.serve` now multiplexes leases and runs over the held connection and `Run` shares one scheduler across pairings; a farm of this build answers a caller of the older protocol by Hello alone, as before.
