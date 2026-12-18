---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/watch.go:352
    summary: The watcher's binary re-exec can run while the dobby check's BeamUpWorktree is in flight, cutting the dobby or orch start halfway and dropping the check's in-memory state.
    fix: "Serialize the binary re-exec with the dobby check's start. Add a `dobbyStart sync.Mutex` field to `orchCLI` (internal/orchcli/cli.go:83). In `primeDobbyWatch` (internal/orchcli/dobbywatch.go), make the `Start` closure lock `c.dobbyStart` around `BeamUpWorktree(prime, prime.WorktreeName)`. In the watch verb (internal/orchcli/watch.go:352), replace `watcher.WatchBinary(selfexec.New().Check)` with `watcher.WatchBinary(func() { c.dobbyStart.Lock(); defer c.dobbyStart.Unlock(); selfexec.New().Check() })`. Check execs and does not return when it execs, so the lock is held only until the process is replaced. Then add one sentence to the `WatchDobby` doc comment (internal/orchengine/dobbywatch.go) and to the orchcli doc.go section: the check keeps its state in memory, so a watcher re-exec or restart begins a new absence and may start the dobby once more."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchengine/dobbywatch.go:107
    summary: A start that finds the dobby already live, as after a slow re-exec or an operator's beam start, is reported to the orch as a restart, because dobbyStartError returns nil for OutcomeLive.
    fix: "In `dobbyCheck.read` (internal/orchengine/dobbywatch.go), read `c.watch.Live()` once more right before `c.watch.Start()`. When it answers live with no error, reset the absence (`c.goneReads, c.started, c.startOK, c.goneAgainTold = 0, false, false, false`) and return without starting or owing a line. Add a row to `TestWatchDobby` in which the third read, the re-read before the start, answers live: it wants 0 starts and no post. The `live` script then needs to cover that extra read."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/daemonwakeups_test.go:26
    summary: The new unbounded wait is listed in PATTERN-daemon-wakeups' background, but not in the guard's `unboundedWaitFiles`, so the sub-second literal scan never covers it.
    fix: "Add `\"internal/orchengine/dobbywatch.go\"` and `\"internal/orchcli/dobbywatch.go\"` to `unboundedWaitFiles` in cmd/lym/daemonwakeups_test.go, next to `\"internal/orchengine/watchloop.go\"`."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/dobbyengine/scope.go:29
    summary: The confine doc and the change description say a host with no systemd logs the failed scope at Info. A Linux host without systemd whose environment names a user bus fails with busctl missing or the manager refusing, and that wraps ErrMemoryCap alone, so it logs at Warn with a dobby.log line.
    fix: "In internal/dobbyengine/scope.go:29, change `a host with no user bus, or one with no systemd, logs that at Info alone, since it never starts one.` to `a host with no user bus, or Windows, logs that at Info alone, since it never starts one.` In _lym/landing/summary.md:17, change `A host with no user bus or no systemd logs that at Info` to `A host with no user bus, or Windows, logs that at Info`."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/loop.go:855
    summary: tick's re-seed of a lost state record writes the pid, start time and ticks but not the cgroup, so the next fresh dobby cannot read the OOM kill of this one.
    fix: "In `daemon.tick` (internal/dobbyengine/loop.go:855), change `s.PID, s.StartTime, s.StartTicks = os.Getpid(), now.UTC().Format(time.RFC3339), d.startTicks` to `s.PID, s.StartTime, s.StartTicks, s.Cgroup = os.Getpid(), now.UTC().Format(time.RFC3339), d.startTicks, d.cgroup`."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:70
    summary: The blast radius is `dobby`, but the diff also changes the orch watcher process. Its new goroutine runs BeamUp, which can relaunch or renew the orch, spawn a watcher and start the relay.
    fix: "In _lym/landing/summary.md:70, change `**Blast radius:** dobby` to `**Blast radius:** hub`."
  - id: F7
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/doc.go:522
    summary: Two edits to dobbyengine's doc.go trace to no goal point. One drops the words `the orch` from the batched-report bullet. The other rejoins the chase paragraph at line 358 onto one line.
    fix: "In internal/dobbyengine/doc.go:522, restore the bullet as it was at the merge base: `//   - The hand-backs, chases, run notices, landing notices and lym settles the dobby sends the orch` followed by `//     each carry an event class.`. At line 358, restore the two lines `//     A chase that finds no orch strand counts as sent, so the post still follows,` and `//     but it writes no chase event.`."
---

The diff does what the board entry asks.
The dobby moves itself into a `lym-dobby-<pid>.scope` capped at the new `beam.dobby_memory_max_mib`, whether `lym beam start` ran in a pane or in a host shell.
The prime's orch watcher reads the dobby's lock once a minute, starts a dobby gone at two reads in a row once per absence, and mails the orch once.
A fresh dobby logs an OOM kill of its predecessor that the kernel journal records.
Deliberate stops are not fought: `beamDown` removes the orch strand before it ends the dobby, and the watcher leaves at its next tick, about 2 s later, long before the check's second read.
No finding is BLOCKING.

### [MEDIUM] The watcher's re-exec can cut the dobby check's start in flight

**Location:** internal/orchcli/watch.go:352

**Issue:** `Watcher.Run` calls `binaryCheck`, an exec that never returns, whenever `restartSafe` holds (internal/orchengine/watchloop.go:223-224).
`restartSafe` reads only the orch phase and the pause record.
It never looks at the dobby check, which runs on its own goroutine.
A `BeamUpWorktree` running at that moment is killed partway through, whether it is spawning the dobby or relaunching or renewing the orch under `start.lock`.
The stop that `startDobbyWatch` returns waits for a start in flight (internal/orchcli/dobbywatch.go), but it runs only after `Run` returns, and an exec never returns.
The exec also drops the check's memory: its owed lines, `started` and `goneAgainTold`.
A dobby that keeps dying then gets one more start and one more pair of mails after each watcher re-exec.

### [LOW] A dobby found live by the start is reported as restarted

**Location:** internal/orchengine/dobbywatch.go:107

**Issue:** `BeamUpWorktree` → `dobbyStartError` returns nil for `dobbyengine.OutcomeLive`.
Suppose the dobby takes its lock after the second not-live read, as after a slow re-exec or an operator's `lym beam start`.
The check's start then finds it live, and the orch is still told "the orch watcher started it again".

### [LOW] The guard's file list misses the new wait

**Location:** cmd/lym/daemonwakeups_test.go:26

**Issue:** The background's guard scans "a declared list of the unbounded-wait files".
The diff lists the new check under "What counts" in pattern/PATTERN-daemon-wakeups.md, but `unboundedWaitFiles` names neither `internal/orchengine/dobbywatch.go` nor `internal/orchcli/dobbywatch.go`.
That second file holds `dobbyCheckInterval`.

### [LOW] The doc and the description misstate the no-systemd log level

**Location:** internal/dobbyengine/scope.go:29

**Issue:** `confine` logs at Info only for an error that wraps `proc.ErrNoUserBus` or `errors.ErrUnsupported`.
`busctlPath` returns `ErrNoUserBus` only when the environment names no user bus.
Take a Linux host without systemd whose environment sets `XDG_RUNTIME_DIR`.
It fails with `busctl` not on PATH, or with a manager that refuses the scope, and both wrap `ErrMemoryCap` alone.
So it takes the Warn branch and writes a `dobby.log` line on every start.
The doc comment at scope.go:29 and summary.md:17 both claim Info.

### [LOW] A re-seeded state record loses the cgroup

**Location:** internal/dobbyengine/loop.go:855

**Issue:** When a tick finds `s.PID == 0`, it writes the pid, start time and ticks but leaves `Cgroup` empty.
`logPreviousEnd` returns early on an empty `Cgroup`, so the next fresh dobby cannot log an OOM kill of this one.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md:70

**Issue:** The diff adds a goroutine to the prime's `lym orch watch` process, and that goroutine runs `BeamUp`.
`BeamUp` can relaunch or renew the orch, spawn a watcher and start the Slack relay.
A fault there reaches the orch and the hub's bring-up, not the dobby alone.
The door call of `two-way` holds.
The new `cgroup` record key is `omitempty` and is read only by the new binary.
The new config key is only warned about as unknown in a tracked layer an older binary reads.

### [NIT] Doc edits that trace to no goal point

**Location:** internal/dobbyengine/doc.go:522

**Issue:** The batched-report bullet loses "the orch".
The chase paragraph at line 358 is rejoined onto one line with its wording unchanged.
No goal point asks for either edit.

## Rejected

- PATTERN-autonomy-module violation by the watcher's DOBBY-signed mail: the rule covers a dobby's line; this is the watcher's notice that the dobby is absent, which a dead dobby cannot hand to the module, and it takes the route `beam start` already uses for a refused dobby start.
- A deliberate stop restarted by the check: `beamDown` and the hub stop remove the orch strand before they end the dobby, and `strandNotLive` ends the watcher at its next 2 s tick, well before the check's second read a minute on.
- BeamUp in the watcher releasing its own watch lock: the lock is `flock`, which is per open file, so `WatcherLive` reads the watcher as live and the watcher keeps its lock.
- `NotifyOrchAt` dropping a line when no orch strand is recorded: that is its documented contract, and the watcher posts only while its own strand lives.
- A read error that does not reset `goneReads`: the documented "acts on nothing" holds, and the two misses still straddle the error.
