---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/runpusher/run.go#pushUntilLevel
    summary: The board entry's Aim asks to find why a pusher stops attempting across a suspend while it keeps its lock and to fix that; the diff adds only the takeover backstop, and its Root-Cause trailer names the newcomer's deference rather than the stall.
    fix: "site not found — find the wait the stalled holder blocked in, then fix that wait, keeping the takeover as the backstop. The incident's entry held first_owed and no last_attempt, so the board was due at once (nextDue, run.go:584-602) and the holder never reached recordAttempt. It hung before or inside its attempt, not in an interval wait. The waits reachable on that path that run no git child, all unverified as the cause: the unbounded blocking lock.AcquireWriteLock on lym-push-round.lock in gitrepo pushInRound (internal/gitrepo/pushround.go:115); the board pusher's pause-gate wait, pauserecord.Network to WaitUncovered with a background context (internal/pauserecord/hold.go:456); and the blocking ledger lock that pushledger.Update and MarkMilestone take inside awaitDue and markOwed (internal/pushledger/ledger.go:145,227). Bound or correct the wait you identify, add a row that drives it, and put the identified defect in a Root-Cause trailer on a new commit. If the code cannot establish the cause, leave the takeover in place and defer this finding to the run's parent, who rules whether the backstop alone meets the Aim."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/holder.go#endHolder
    summary: With no holder record, endHolder ends nothing and logs nothing, while lockOrTakeOver has already logged at Warn that it ends the holder and takes over. Every pusher hung under the older build wrote no record, so none of them is ever taken over.
    fix: "In endHolder, when ReadJSON reports found false, log at Warn that the lock's holder left no holder record and so cannot be ended, naming the target. In lockOrTakeOver, move the Warn that says this pusher ends the holder and takes over to after a second Lock that succeeds, and log nothing claiming a takeover otherwise. To also reach holders an older build started, fall back on a missing record to the runproc record under runproc.HubOwner with role runproc.RolePush whose args are the target's pusher command, ending it through runproc.EndRecord. Unverified: that the args a fabricengine-spawned pusher registers (pushSpawnCommand, internal/fabricengine/spawn.go:76-86) equal pusherRequest(t).Args for the prime, and which runproc listing call exposes Args."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/holder.go#holderStalled
    summary: A newcomer that took the lock over still reads as stalled until its first recordAttempt, so a second newcomer racing in that window reads the new pid from the holder record and ends the fresh holder, possibly mid-push. After a wake, board writes and dobby ticks arrive together.
    fix: "Add a field such as Since time.Time to holderRecord, set to the time lockAsHolder takes the lock. Have holderStalled read the holder record too, through holderPath of the target, and read a holder as stalled only when now is past both the ledger deadline plus stalledHolderGrace and the record's Since plus stalledHolderGrace. holderStalled takes Deps, which carries no Target, so pass the record path, or a read seam on Deps, from both Run and start. Add a TestRun row where the ledger entry reads stalled but the holder record's Since is a minute old, and assert that no holder is ended."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/start.go:222
    summary: When the stalled holder cannot be ended (no record, registered nowhere, or survivors), every start spawns a pusher that logs a takeover and exits, on every board write and every dobby tick, with no back-off and no record of the failed takeover.
    fix: "When lockOrTakeOver's EndHolder ends nothing or fails, write that outcome into the target's owed entry through recordDeclined, with a new reason constant such as reasonHolderNotEnded. In start's not-free branch, spawn over a stalled holder only when the entry's Declined is not that reason, or when the entry's last attempt is older than stalledHolderGrace, so a takeover is retried at most once per grace. endHolder must report whether it ended anything for this to work, for example by returning the count of ended processes. Add a TestStart row that seeds that declined reason over a held lock and asserts no spawn."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/runpusher/holder.go#attemptDeadline
    summary: A landing target's entry after a landed attempt never reads as stalled, so a landing holder hung in awaitMark's wait, or in awaitDue when the landings changed during its push, is deferred to forever, against the Aim's whatever-the-cause rule.
    fix: "Give the landing holder a liveness signal the newcomer can read. Add a heartbeat time to holderRecord, which the holder rewrites at the end of each awaitMark wait (run.go:514) and each awaitDue wait (run.go:560). In attemptDeadline's landing-after-landed case, return the heartbeat plus ceilingInterval(deps) as a known deadline in place of unknown. Narrow that case to the holder waiting on the mark only, which the heartbeat's writer can record. Unverified: a write per wait stays within the PATTERN-daemon-wakeups budget, since the waits are minutes long."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/runpusher/run_test.go#TestRun
    summary: The Aim asks for a test that shows a newcomer taking over from a stuck holder. The new rows fake both Lock and EndHolder, so lockAsHolder, the holder record and endHolder's call into runproc.EndRecord run in no test, and these are the code that picks which pid to kill.
    fix: "Add one test that holds the real pusher lock in a child process registered under runproc.HubOwner, with a holder record naming that child's pid. Seed a stalled ledger entry, run Run with the production Deps.Lock and Deps.EndHolder from NewDeps, or at least lockOrTakeOver over them, and assert the child is gone and the lock acquired. Unverified: which tier and which internal/testkit kit can start and register such a child; PATTERN-test-speed puts a spawning test above tier0, and PATTERN-test-isolation names the kits to use."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/holder.go#holderRecord
    summary: The holder record stores only a pid and is never removed, so a stale record whose pid was reused by another HubOwner process, such as the board server or the Slack relay, makes EndRecord's pid-only match end that process.
    fix: "Store the holder's start time in holderRecord, read at lockAsHolder through proc.StartTime(os.Getpid()). In endHolder, before calling runproc.EndRecord, skip the end and log at Warn when proc.StartTime(holder.PID) differs from the recorded one or the process is gone. Unverified: proc.StartTime's signature is (pid int) (string, bool), as the ender's seam at internal/runproc/end.go uses it."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:114
    summary: The PusherDirName doc, and the lymdirs package doc at internal/lymdirs/doc.go:27, say the pusher directory holds only the pusher locks, but it now also holds each target's holder record and that record's state lock.
    fix: "In internal/lymdirs/dirs.go:114-115 and internal/lymdirs/doc.go:27, say the directory holds each push target's pusher lock and the record of the process holding it."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:23
    summary: The background says a detached push spawn starts the target's pusher or leaves the commit to the one running; a start over a holder an hour past its due attempt now ends that holder and takes the lock.
    fix: "Extend the bullet at pattern/PATTERN-pair-remote.md:23: a start over a running pusher whose owed attempt is an hour past its latest due time ends that pusher through runproc and takes its lock."
---

### [BLOCKING] The stall's cause is neither found nor fixed

**Location:** `internal/runpusher/run.go#pushUntilLevel`

**Issue:** The Aim opens: "Find why a pusher stops attempting across a suspend while it keeps its lock, and fix it, so a wake never leaves a target unpushed."
Its liveness check comes in addition to that fix, under "Whatever the cause".
The diff builds only the liveness check.
The change description concedes that the logs "don't show which wait it was blocked in".
The commit's `Root-Cause:` trailer names the newcomer exiting on a held lock.
That is the gap the backstop closes, while the holder's stall goes untouched.
A holder that hangs the same way still stalls for an hour or more after every wake before any takeover, and none takes place while no start comes.

### [MEDIUM] A missing holder record makes the takeover a silent no-op

**Location:** `internal/runpusher/holder.go#endHolder`

**Issue:** `endHolder` returns nil on `!found` (`holder.go:81-83`) without a log.
`lockOrTakeOver` has already logged that it ends the holder and takes over (`holder.go:104`), and its second `Lock` fails.
Pushers hung under the build before this change wrote no holder record.
After the upgrade, the log reports takeovers of those pushers that never happen.

### [MEDIUM] Racing newcomers end the pusher that has just taken over

**Location:** `internal/runpusher/holder.go#holderStalled`

**Issue:** Stall is read from the ledger alone, which reads stalled until the new holder's first `recordAttempt` after its push (`run.go:432-449`).
In that window, a second newcomer reads the new holder's pid from the record it has just written (`holder.go:71`) and ends it.

### [MEDIUM] A holder that cannot be ended makes every start spawn a pusher

**Location:** `internal/runpusher/start.go:222`

**Issue:** `start` spawns whenever the holder reads stalled, whether or not an earlier takeover could end it.
With no record, a holder registered nowhere, or survivors, each board write and each dobby tick spawns a pusher that logs and exits, without end.

### [MEDIUM] A landing holder after a landed attempt is exempt from the liveness check

**Location:** `internal/runpusher/holder.go#attemptDeadline`

**Issue:** The case at `holder.go:131-132` answers unknown, so a hung landing holder keeps its target unpushed as long as it lives.
The case also covers a holder in `awaitDue` whose landings changed during its push (`run.go:458-463`), which waits on a known due time.

### [MEDIUM] No test takes over a real held lock

**Location:** `internal/runpusher/run_test.go#TestRun`

**Issue:** The rows fake `Lock` and `EndHolder` (diff `run_test.go` fake at the `EndHolder` field).
Nothing exercises the pid record or the end of a real process, the code that decides which process is killed.

### [LOW] A stale holder record can end an unrelated hub process

**Location:** `internal/runpusher/holder.go#holderRecord`

**Issue:** The record carries no start time and is never removed, and `runproc`'s `EndRecord` matches on pid alone (`internal/runproc/end.go:152`).

### [LOW] The lymdirs docs still say the pusher directory holds only locks

**Location:** `internal/lymdirs/dirs.go:114`

**Issue:** `holderPath` now writes `<target>.holder.json` and its state lock beside each pusher lock.

### [LOW] PATTERN-pair-remote's pusher bullet omits the takeover

**Location:** `pattern/PATTERN-pair-remote.md:23`

**Issue:** The bullet says a spawn leaves the commit to the running pusher, while a start can now end that pusher.

## Rejected

- lens:code-correctness F6 (a ledger read error in `holderStalled` now fails the verb): an unreadable ledger is a real failure, and `Run` already returns every other read failure, such as `Ahead`'s, the same way; nothing is written to the ledger on that path.
- Handler check, ending a healthy holder just after a wake (focus entry 3): the ledger's wall-clock times make the first newcomer after a long suspend end a holder whose monotonic timer has not yet fired.
  That holder is waiting or at most mid-push, and the parent step takes its lock without waiting (`parentseams.go:88-106`), so the end leaves no state broken; no finding.
