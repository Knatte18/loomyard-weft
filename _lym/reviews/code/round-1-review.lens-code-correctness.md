```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens, running each changed function and branch on a concrete input.

**Cases run**
- `confineDobby` (`internal/beamcli/dobbyscope.go`):
  - Re-exec already in `lym-dobby-<pid>.scope`: returns `current` and spawns nothing. Correct.
  - Fresh start in the pane scope with limit 0: `startScopeArgs` sets no memory property and no `memory.max` check runs. Correct.
  - `CapProcessMemory` fails: returns the pane cgroup and the error. Correct.
  - Windows: `ProcessCgroup` errors, so `current` is "", and the cap error wraps `ErrUnsupported`. Correct.
- `dobbyConfine` under a test binary: returns nil. Correct.
- `daemon.confine` (`internal/dobbyengine/scope.go`):
  - nil Confine: no-op. Correct.
  - `LoadConfig` fails: limit 0, Warn logged, uncapped scope. Correct.
  - `DobbyMemoryMaxMiB` 2: 2097152 bytes. Correct.
  - Error wraps `ErrNoUserBus` or `ErrUnsupported`: Info. Correct.
  - Any other error: Warn plus a `dobby.log` line, and `d.cgroup` = the pane cgroup, so the next start can still read the pane's OOM kills. Correct.
  - Linux with a user-bus variable set but no `busctl`: the error wraps only `ErrMemoryCap`, so it logs at Warn with a `dobby.log` line on every start, not at Info. The handler owns that doc-claim mismatch.
- `logPreviousEnd`:
  - PID 0, empty cgroup, or nil `OOMKills`: returns. Correct.
  - Journal read fails: Warn, nothing logged. Correct.
  - Kills `[{3549190}, {3549189}]` with previous 3549189: logs once. Correct.
  - Previous pid equals our own pid (pid reuse, ticks differ): the cgroup name pins the pid, so no false match. Correct.
- `recordStart`:
  - Own pid and same ticks (re-exec) → `recordCgroup`. With `d.cgroup` "" it writes nothing; with a new scope it writes it. Correct.
  - Own pid and no ticks: Cgroup is written only when non-empty. Correct.
  - Fresh start, record found: logs the previous end, then rewrites PID, ticks and Cgroup. Correct.
  - Not found: no journal read. Correct.
- `recordCgroup` with the same cgroup: no write. Correct.
- `tick` (unchanged code): when the record's PID is 0 it writes the PID without a Cgroup. Recorded as F3.
- `proc.ProcessCgroup` / `processCgroupPlatform`: a missing `/proc` entry returns an error; `processOOMKillsPlatform` keeps its old error text. Correct.
- `WatchDobby` / `dobbyCheck.read`, live sequences:
  - FF: start, one post. Correct.
  - FFFF after a start that succeeded: "gone again" posted once, and reads 5 and 6 post nothing. Correct.
  - Failed start then FFF: one post, no retry. Correct.
  - F, read error, F: the error does not reset `goneReads`, so the start runs on the third read. Acceptable under "acts on nothing".
  - FF where `BeamUp` finds the dobby live (re-exec race): `dobbyStartError` returns nil for `OutcomeLive`, so the orch is told the watcher "started it again" when it started nothing. Recorded as F2.
- `postOwed`:
  - Post fails: retried after the next read, order kept. Correct.
  - `NotifyOrchAt` finds no recorded strand: it returns `(false, nil)`, so the line counts as sent and is dropped, with only a log line. Acceptable per `NotifyOrchAt`'s contract.
- `startDobbyWatch` / `primeDobbyWatch`:
  - A beam: no-op stop. Correct.
  - `DobbyGeometry` fails: Warn, no check. Correct.
  - A second watcher that gets `ErrWatcherRunning`: its first read would come a minute in, but `Run` returns within about a second and the stop cancels the check. Correct.
- Watcher re-exec while a start is in flight: the `startDobbyWatch` stop waits for a start in flight, but the re-exec path does not. Recorded as F1.
- `BeamUp` called from inside the watcher process: `WatcherLive` tries the lock on a fresh fd, and the lock is `flock`, which is per open file, so it reads live and never releases the watcher's own lock. Correct.

**Findings**

F1. **MEDIUM**, design, `internal/orchcli/watch.go:350-353` with `internal/orchengine/watchloop.go:223-224`
The watcher's binary re-exec can cut a dobby start that is in flight.
`Run` calls `binaryCheck` (an exec that never returns) whenever `restartSafe()` holds. `restartSafe` reads only the orch phase and the pause record, not the dobby check's goroutine. A `BeamUpWorktree` running at that moment (spawning the dobby, or relaunching or renewing the orch under `start.lock`) is killed partway through.
After the exec the check's memory (`started`, `goneAgainTold`, owed lines) is gone too. That loses a pending orch line, and a dobby that dies again gets one more start and mail per watcher re-exec.
The stop `startDobbyWatch` returns waits for a start in flight (`internal/orchcli/dobbywatch.go:41-44`), but that stop only runs after `Run` returns, which the exec never does.

F2. **LOW**, design, `internal/orchengine/dobbywatch.go:113-118`
A start that finds the dobby already live is reported to the orch as a restart.
`BeamUpWorktree` → `dobbyStartError` returns nil for `dobbyengine.OutcomeLive` (`internal/orchcli/start.go`, `dobbyStartError`). Two not-live reads a minute apart, followed by a dobby that took its lock in between (a slow re-exec, or an operator's `beam start`), produce "the dobby of prime was not running, so the orch watcher started it again", though nothing was started.

F3. **LOW**, design, `internal/dobbyengine/loop.go:854-856`
`tick`'s rewrite of a lost record leaves `cgroup` empty.
When a tick finds `s.PID == 0`, it rewrites the PID, start time and ticks but not `s.Cgroup = d.cgroup`. The next fresh dobby's `logPreviousEnd` then returns early on `previous.Cgroup == ""`, so an OOM kill of this dobby goes unlogged.

Tool calls:
1. grep of `internal/lock/oslock`, `internal/selfexec/selfexec.go` and `WatcherLive`: to check whether the watcher's own `BeamUp` call could release its watch lock (`flock` versus `fcntl`), and that `Check` execs. The manifest did not cover the lock primitive or `selfexec`.

No throwaway repositories were created.
