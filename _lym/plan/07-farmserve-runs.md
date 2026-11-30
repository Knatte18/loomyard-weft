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
- `internal/farmserve#dialLoop`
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
- `internal/farmserve#runEnvKey`
- `internal/proc#PIDsWithEnv`
- `internal/proc#SignalProcess`
- `internal/testkit/lymbin#BuildFarm`

**Intent:**
The farm side of a tier run: D14's lease and queue, D10's tree and free-space check, and D12's runner start and end.

`Run` makes one `scheduler` over `Options.Slots` and the RAM root's `freeMB`, shared by every pairing's dial loop, so the farm's slot count holds across hubs.
`scheduler.request` queues a request by its priority (lock holder, implementer, other), then by arrival, and clamps a slot count above the farm's, or of 0, to every slot (D14).
It grants the head of the queue once enough slots are free; before a grant it checks the RAM root's free space against 4096 MB, a named constant, and answers busy, not granted, while it is short (D10; D13's trim belongs to another part).
A server with no RAM root, card 5's failed mount, gives a `freeMB` that fails, and the scheduler refuses each request naming the root and its way forward.
Bound: the Go caches in the RAM root (card 5) grow until D13's trim lands; until then a root they fill answers busy, each call runs locally and never gets a false verdict, and the busy reason names the two cache directories as what to remove.
`cancel` drops a queued request, or releases a granted one, and a grant that reaches a request already cancelled is released at once (D14).
`release` frees a granted run's slots and grants the next.
`report` returns the queue report: slots, holders with their starts and expected seconds, and queued requests.
The dialer sends `FrameQueueReport` with the report on connect and whenever the scheduler's holders or queue change.

`dialer.serve` reads the connection through a `farmwire.Mux`, and no receiver it hands the Mux ever blocks, so one run's data never holds back another run's lease, start or cancel frames (D3).
The scheduler's answers and the queue reports go out from goroutines other than Serve's.
A `FrameLeaseRequest` goes to the scheduler, whose answer goes back as `FrameLeaseAnswer` with the farm's machine name and, once granted, a new run directory from `ramRoot.newRun` whose `tree` path it carries.
A granted run whose `FrameRunStart` never came, cancelled by `FrameRunCancel` or by a lost connection, has that run directory removed and its slots released.
A `FrameRunStart` for a granted run registers the run on the Mux and starts a `runSession`: the run's data frames are the tree's tar stream, ended by an empty `FrameRunEnd`.
The run's Mux receiver appends each data frame's body to a spool file under the run's `tmp` sibling, from which the session's unpack goroutine reads, waiting at the spool's end until more arrives, the empty `FrameRunEnd` closes it, or the run is cancelled.
A `FrameRunCancel` or a lost connection before the runner starts ends that wait and the unpack, and `run` returns no result having started no runner, after which the run directory is removed, the run unregistered and its slots released; on a connection still held the session then sends an empty `FrameRunEnd`, as for every run that ends with no result.
The farm cannot slow the sender on the shared connection, so the spool, bounded by the RAM root rather than by `farmwire.RunBufferBytes`, lets an unpack fall behind the upload; a spool write that fails, as on a full root, ends that run with no verdict.
`runSession.run` unpacks the tar into `tree`, refusing an entry of any type other than a regular file, a directory or a symlink, an entry whose path leaves `tree`, an entry with a path component `.git`, which `git ls-files` never lists, so `InitEmpty` never writes through an entry the stream made, and an entry whose parent path runs through a symlink an earlier entry of the stream made, checked with `Lstat` on each parent component below `tree`.
It creates each regular file and symlink with no existing entry at its path, a file through `O_CREATE|O_EXCL|O_NOFOLLOW`, so an entry naming a path an earlier entry made is refused rather than written through.
So an authenticated caller's stream writes only below `tree`, though the production server runs as root.
It then runs `gitrepo.InitEmpty` there with the request's exclude patterns, then starts `Options.RunnerBinary run <run directory>`, logged and waited on (`PATTERN-child-processes`), in a process group of its own, with `runEnvKey` set to the run directory's name in its environment, the request on its stdin held open, its stdout to `farmwire.NewRunWriter`, file descriptor 3 a pipe it reads the result from, and a `WaitDelay` of the request's pipe wait, so a process that escaped and holds the runner's stdout cannot hang the wait.
`dialer` holds the unpack as a seam field, nil meaning the tar unpack above, which `dialer.serve` passes to each `runSession` it builds, so a test that builds the dialer can hold one run's unpack.
A refused entry, a failed `InitEmpty` and a runner that does not start each log their cause at Warn and end the run with an empty `FrameRunEnd`, no verdict, so the caller reruns locally (overview, D17).
While the runner runs it reads `freeMB` once a second through `Options.After` and sets the result's low-free-space flag once it falls under 256 MB (D12).
The overdue end below waits through `runSession`'s seam field `overdueAfter`, nil meaning `time.After`, and the grace wait runs on a real timer; neither goes through `Options.After`.
A goroutine reads the result pipe from the runner's start, so a result larger than the pipe's buffer never blocks the runner.
When the runner exits it sends the result as the body of `FrameRunEnd`, or an empty `FrameRunEnd` when no result came, which the caller takes as no verdict (D17).
A `FrameRunCancel`, a run whose runner outlives its timeout plus twice the grace, or a lost connection closes the runner's stdin and waits up to the grace for it to exit.
However the runner ended, by itself, by a crash such as an OOM kill, or past that wait, once the runner's wait returned or that wait ran out the session kills the runner's process group and every process whose environment carries the run's `runEnvKey` entry, through `proc.PIDsWithEnv` and `proc.SignalProcess`, since each tier command and the prebuild run in a process group of their own.
It then waits for a runner it killed, and takes the result the pipe's reader holds once the read reaches end of file or the request's pipe wait after the kill has passed, whichever comes first, so a process that escaped the kill and holds file descriptor 3 cannot hang the session.
Only then does it remove the run directory, unregister the run and release its slots (D10, D12).
The end through the run's PID namespace is farm-runner-namespaces'; until then the runner's process group and the run's environment entry are the bound, and a process that clears its environment and leaves the group escapes it.
A lost connection cancels every run and queued request of that caller.

`Options` gains `RunnerBinary`, which `cmd/lymfarm`'s serve sets to its own executable.
The Mux makes `farmwire.Mux.Register` reachable from a `main`, so its `testOnlyCodeAllowed` entry, which names this task, is removed.
The free-space sampler's file joins `unboundedWaitFiles`, and `PATTERN-daemon-wakeups.md`'s list of loops gains a bullet for it: it wakes once a second only while a run is active.
The `dialLoop` doc comment and the dial-loop bullet of `PATTERN-daemon-wakeups.md` drop "it spawns nothing": each run's runner start is driven by a run start frame on the held connection, and is no timed wake.

`TestScheduler` is tier0, in package `farmserve`, over a fake `freeMB` and clock, and records each answer.
Rows: two requests of one slot on a one-slot farm grant the first and grant the second only after `release`; a lock holder's request arriving after an other's queued one is granted first; a request for 0 or 5 slots on a two-slot farm is granted two; free space at 4000 MB answers busy and grants nothing; a `freeMB` that fails refuses naming the root; a request cancelled while queued is never granted; cancelling a granted run frees its slots for the next; `report` lists the holder with its start and expected seconds and the queued count.
It adds about 0.05 s to one tier0 run.

`runsession_integration_linux_test.go` is tier1, in package `farmserve`, and drives `runSession.run` with a run directory under `t.TempDir()`, the built `lymfarm` from `lymbin.BuildFarm` as runner binary, as `PATTERN-test-isolation` allows after card 6, a fake `freeMB`, a fake `After` that fires at once, and in the request a timeout of 1 s, a grace of 2 s and a pipe wait of 100 ms, the grace well above the pipe wait and the runner's own start.
Rows:
- a tar whose entry names `../escape` ends with no result, starts no runner and writes nothing outside `tree`;
- a tar holding a symlink to a directory outside `tree` and then a file under the link, one holding a symlink to a file outside `tree` and then a regular entry of the link's own name, one holding a hard-link entry, and one holding a `.git/info/exclude` symlink to a file outside `tree` each end with no result and write nothing outside `tree`, the last leaving that file unchanged;
- a context cancelled while `tree` is a pipe the test never closes ends with no result, starts no runner, and leaves the run directory removed and the run's slots released;
- a request whose command is `sleep 600`, over a session whose `overdueAfter` returns a wait that never fires, returns a result whose timeout flag is set under a deadline of a minute, and the run directory is removed afterwards;
- a runner binary that is a test shell script ignoring its closed stdin and SIGTERM, and that starts a `sleep` in a process group of its own carrying the run's environment entry, ends after the timeout plus twice the grace with no result, both processes gone, the run directory removed and the run's slots released;
- a runner binary that is a test shell script starting a `sleep` in a process group of its own carrying the run's environment entry and then killing itself with SIGKILL ends with no result, the sleep gone, the run directory removed and the run's slots released;
- a `freeMB` reading 100 MB, under a request with a timeout and a grace of a minute each, gives a result with the low-free-space flag;
- a passing `true` command, under a request with a timeout and a grace of a minute each, gives its result, and the run directory is gone once `run` returns;
- a request with a timeout and a grace of a minute each over a command that writes a marker file and then runs `sleep 600`, whose context the test cancels once the marker appears, as a `FrameRunCancel` cancels it, returns no result under a deadline of 30 s, so only the closed stdin can have ended the runner;
- over `dialer.serve` on a `net.Pipe` handshake the test scripts, with the dialer's unpack seam holding a first run's unpack, and a second run whose request carries a timeout and a grace of ten minutes each and a command that writes a marker file in its tree and then runs `sleep 600`, the second run's `FrameRunCancel`, which the test sends once the marker appears, still flows: the test's end receives the second run's empty `FrameRunEnd` under a deadline of a minute while the first unpack is still held, and the test releases the first afterwards.

**ImpactSummary:** `dialer.serve` now multiplexes leases and runs over the held connection and `Run` shares one scheduler across pairings; a farm of this build answers a caller of the older protocol by Hello alone, as before.
