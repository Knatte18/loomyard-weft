---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/lock/oslock/oslock.go#recordHolderAt
    summary: "Every exclusive acquire by path now follows a symlink at the lock path, truncates its target, writes JSON into it and empties it on release, so a confined session can make a host process destroy any file the user can write"
    fix: "Open the record file without following a link. Move the open out of `recordHolderAt` into a per-platform function in package `oslock`: in `flock_linux.go` it calls `os.OpenFile(lockPath, os.O_WRONLY|syscall.O_NOFOLLOW|syscall.O_NONBLOCK, 0)`, then `Stat`s the opened file, and closes it and returns an error unless `Mode().IsRegular()`; in `flock_other.go` it returns an error, so no record is written there (see F2). `recordHolderAt` keeps returning nil on an error, which leaves the lock held with no record. Do not import `internal/fsx` for this: `testmainClosure` in `internal/testkit/enforcement_test.go` limits oslock's imports. This guards the last path component only; a linked parent directory still leads to a file of the lock's own name. Also correct the comment on `Lock.record`: Release empties the file the record was written to, which is not the locked file when the path was replaced between the take and the open. In `internal/lock/lock_test.go`, inside the Linux-only block of `TestTryAcquireWriteLock`, extend the existing no-follow subtest: write a file with content, link a second lock path to it, call `lock.TryAcquireWriteLock` on the link, release any lock it returns, and assert the file's content is unchanged."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/lock/oslock/oslock.go#writeHolder
    summary: "On Windows no holder is ever recorded: gofrs/flock locks byte 0 with LockFileEx, a mandatory lock, so the write at offset 0 through a second handle fails, and neither the code nor the change description says so"
    fix: "State the limit and make it explicit. With F1's fix, `flock_other.go` writes no record. Say in the package comment of `internal/lock/oslock/oslock.go` and in the doc comment of `HolderNote` in `internal/lock/lock.go` that a holder is recorded on Linux only, and add the same to the design decisions in `_lym/landing/summary.md`. Unverified: the failure was read from `flock_windows.go` (offset 0, length 1) and Windows lock semantics, not run on Windows."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/lock/lock.go#HolderNote
    summary: "The record holds a bare pid, so a holder inside a tent's PID namespace is looked up in the reader's namespace: a live holder reads as exited, or an unrelated process is named; a reused pid is misnamed the same way"
    fix: "Record what identifies the process. Add `pid_namespace` and `start_time` string fields to `oslock.Holder`, filled in `writeHolder` from `proc.PIDNamespace()` and `proc.StartTime(os.Getpid())`, each empty when it reports false. This makes oslock import `internal/proc`, so add `modulePath + \"internal/proc\"` to oslock's row of `testmainClosure` in `internal/testkit/enforcement_test.go` (that closure already admits proc, which imports no lym package), and correct oslock's package comment, which says it imports only the standard library and gofrs/flock. In `HolderNote`, when the recorded namespace is non-empty and differs from `proc.PIDNamespace()`, translate the pid with `proc.PIDInNamespace`; when that finds no process or errors, name the recorded pid and command and say the pid belongs to another PID namespace and could not be checked, never that it has exited. When both start times are readable and differ, treat the recorded process as exited. Unverified: which verbs take these locks in-process inside a tent; the agent policy gives a tent write on the worktree, the records and the Bolt checkout."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/fabricengine/coalesce.go:43
    summary: "The entry asks for the holder in other bounded lock waits, but many waits that run out still name none, among them the Bolt push lock that PusherSync takes before the board write lock, and the change description names only the batten waits as left out"
    fix: "Append `lock.HolderNote(<lock path>)` in parentheses to each of these refusals, keeping every wrapped sentinel. In `internal/fabricengine`: `coalesce.go:43`; `hubworkspace.go:276`; `handover.go:204`; `ownerarchive.go:63`; `takeoverwrite.go:147` and `:299`; `pushanchored.go:439`; and `teardownLockRefusal` in `teardownlock.go`, which needs the lock path as a new parameter from its two callers, `teardownlock.go:166` and `remoteteardown.go:571`. Append in fabricengine and leave the texts in `internal/fabriccore` alone, since that package does no I/O. In `internal/hubreconcile`, add a `Holder` field to `LockTimeoutError`, set it at `walk.go:70` and print it in `Error`. In `internal/driftengine`, the refusals after the bounded waits at `capture.go:128` and `compare.go:78`. In `internal/pairteardown`, `loop.go:62`. For the batten waits, `internal/battenshed` may not import `internal/lock` (`battenshedAllowedImports` in `seam_enforcement_test.go`), so add an optional `Holder func() string` to `PrimeLock`, append its text at `primelockwait.go:56` and `land.go:447` when it is set, and fill it with `lock.HolderNote` in `internal/battencli` where the prime lock (`wire.go`) and the land lock (`land.go`) are built; the pinned reasons in `produceroutcomes_test.go` then stay valid for a nil `Holder`. Update the `PrimeLock` comment and the batten bullet of `_lym/landing/summary.md`. In that file, also name the waits left without a holder and why: the waits of `lock.ProbeGrace` that report a second driver or daemon, `pushanchored.go:172`, which has its own holder record, and `pairteardown/cancel.go:236`, whose lock path `HoldRecordsWriteLock` keeps to itself. Unverified: whether a test outside those read pins one of these messages whole."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/cleanup.go:394
    summary: "`lym batten cleanup` restarts the age of every orphan scratch directory it keeps, since its own take of the run and status locks now rewrites those files' modification time, so an orphan cleaned at least daily is never emptied"
    fix: "Leave lock files out of the age. Replace the `fsx.NewestModTime(scratchDir)` call in `cleanupSlug` with an unexported function in `internal/battencli/cleanup.go` that walks scratchDir with `filepath.WalkDir` and returns the newest modification time of the directory itself and of every entry whose name does not end in `lockFileSuffix`, the suffix `emptyScratch` already uses. Return the walk's error unwrapped, so a missing directory still satisfies `errors.Is(err, fs.ErrNotExist)`, which the function checks further down. Leave `fsx.NewestModTime` as it is, since `internal/cleanupcli/scratch.go` uses it too. Rewrite the comment above the call: creating a lock file still changes its directory's modification time, so the age is still read before any lock is taken."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/priority.go:229
    summary: "The comment says a ticket is never written after it is created, which is now false: the waiter's exclusive take writes its holder record into the ticket"
    fix: "In `heldTickets`, replace the clause \"and a ticket is never written after it is created, so a live ticket's modification time does not change\" with the reason that still holds: only a ticket's exclusive holder writes it, and none can hold it while the probe holds its shared lock. Change no code: a locked ticket refuses the shared probe before the comparison is reached."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/lock/oslock/oslock.go:60
    summary: "The comment on holderCommandLimit and the change description say the cut keeps a message body out of the refusal, but the first 200 runes are kept, so a short body lands there whole and a long one in part"
    fix: "Reword the comment on `holderCommandLimit` to say that it bounds the recorded command line, in runes, so a long argument cannot fill the refusal that names the holder. In `_lym/landing/summary.md`, replace \"so a long argument such as a message body stays out of the refusal\" with wording that says the command line is shortened and may still show the start of an argument. No code change is needed: the trace log header already records the whole argv, and `lym slack login` takes its tokens from the terminal or standard input, never from an argument."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/lock/lock.go:76
    summary: "When the lock is released between the timeout and the read, the note says it is held by a process that recorded no holder, though nothing may hold it"
    fix: "Change the text of the `!recorded` case in `HolderNote` to \"no holder is recorded\", which is true of a free lock, a shared holder and a holder that writes no record. Open the exited case with the same words, so it reads \"no holder is recorded; the last record names pid %d running `%s`, which has exited\". Update `wantNotePrefix` of the shared-holder row in `TestAcquireWriteLockWithin` to \"no holder is recorded\". Unverified: that the row still fails once Release no longer empties the record; by reading it does, since the note would then name this live process."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/lock/lock.go:69
    summary: "HolderNote's doc comment says who quotes the result, which the comment rules forbid"
    fix: "Delete the line \"A refusal of a bounded wait on the lock that ran out quotes it.\" from the doc comment of `HolderNote`."
---

The diff builds the record and names the holder in the refusal the entry names, `Renderer.read`, and in six others.
The changed refusals pass the right lock path and keep their wrapped sentinels.
`lym gate test ./internal/lock` passed: 34 tests, none skipped.
The verdict is BLOCKING because of F1.

### [BLOCKING] An exclusive acquire writes through a symlink at the lock path

**Location:** `internal/lock/oslock/oslock.go`, `recordHolderAt` and `writeHolder`

**Issue:** `recordHolderAt` opens the lock path with `os.OpenFile(lockPath, os.O_WRONLY, 0)`, which follows a link. `writeHolder` then truncates the file and writes the record, and `Release` truncates it again.
Before this change, gofrs/flock opened the path `O_CREATE|O_RDONLY`, so the content of a link's target was safe.
The agent policy lets a confined session write its worktree, its records and the Bolt checkout (`internal/tenting/agentpolicy/grants.yaml`), and host processes take locks there by path: `reed.lock` in `internal/reedengine/lock.go`, and the driver lock probe in `internal/battencli/dobbyreads.go`.
A session that links such a path to a file of the user's has the next host acquire destroy that file.
`pattern/PATTERN-tent-git-writes.md` says: "The host opens a file the tent can write without following a link, and takes only a regular file."
Two lenses found this independently. It was read from the code, not run.

A smaller fault sits in the same function: the record goes to whatever file is at the path after the take. If the path was replaced in between, that is not the locked file, contrary to the comment on `Lock.record`.

### [MEDIUM] No holder is recorded on Windows

**Location:** `internal/lock/oslock/oslock.go`, `writeHolder`

**Issue:** `flock_windows.go` locks one byte at offset 0. Windows enforces that lock against every other handle, so `WriteAt(content, 0)` through the second handle fails and the record is dropped.
Every refusal there would say no holder is recorded, and no text states the limit.

### [MEDIUM] The recorded pid is read in the wrong PID namespace

**Location:** `internal/lock/lock.go`, `HolderNote`

**Issue:** `writeHolder` records `os.Getpid()`, which inside a tent is a pid of the tent's own namespace.
A host reader passes that number to `proc.IsAlive`, so it either says a live holder "has exited" or names another process.
`proc.PIDInNamespace` exists for this case.
A killed holder's record has a similar fault: once its pid is reused, the note names the new process while a shared holder has the lock.

### [MEDIUM] Other bounded lock waits still name no holder

**Location:** `internal/fabricengine/coalesce.go:43`

**Issue:** The entry asks for the holder "in other bounded lock waits".
The push lock, hub workspace, teardown, reconcile and drift waits, and batten's prime lock wait, still refuse without one.
The change description gives two reasons for the batten waits, the injected closure and the pinned test text. Neither prevents it, since a second seam can supply the note.
The other omissions are not disclosed.
This is one gap in how the waits were enumerated, so it is filed once.

### [MEDIUM] Cleanup keeps orphan scratch directories young

**Location:** `internal/battencli/cleanup.go:394`

**Issue:** The age of an orphan is the newest modification time below its scratch directory, lock files included.
The same pass then takes the run lock and the status lock there, which now rewrites both files. A dry run does so too when the files exist.
An orphan must go untouched for 24 hours, so one that is cleaned more often than that is never emptied.

### [LOW] A comment's reason about ticket files is now false

**Location:** `internal/gateslot/priority.go:229`

**Issue:** `heldTickets` compares modification times on the ground that a ticket is never written after it is created. `lockNewTicket` now writes the holder record into it.
The outcome is still right, so only the comment is wrong.

### [LOW] The command cut does not keep a message body out

**Location:** `internal/lock/oslock/oslock.go:60`

**Issue:** `holderCommand` keeps the first 200 runes of the command line, so `lym creel post <receiver> "<text>"` puts the start of its text, or all of a short one, in the lock file and the refusal.
The comment and the change description both say otherwise.

### [LOW] A free lock is described as held

**Location:** `internal/lock/lock.go:76`

**Issue:** An empty lock file also means the lock was released just after the wait ran out. The note still says "held by a process that recorded no holder".

### [NIT] A doc comment names its callers

**Location:** `internal/lock/lock.go:69`

**Issue:** The second line of `HolderNote`'s comment says a refusal quotes the result. The comment rules allow no statement of who calls the code.

## Focus entries

- **Writing into lock files:** no caller keeps content of its own in a locked file. Two readers of modification times are affected (F5, F6), and links are followed (F1).
- **Record lifecycle:** the note can misname the holder (F3), misdescribe a free lock (F8), and records nothing on Windows (F2). A partial read does not decode and names no holder.
- **Other bounded waits:** F4.
- **Recorded command line:** the text reaches the refusals and the logs. No secret-bearing argument was found in the verbs read; the wording is wrong (F7).
- **Tests:** the emptied record is pinned by the shared-holder row, and no existing test asserts a changed message whole. The exited-holder clause, the `LockFile` record and the command cut are not pinned. The test-economy rule does not ask for them.
- **Prose against code:** F1, F6, F7 and F9. The entry in `pattern/PATTERN-sole-parsers.md` is accurate.

## Rejected

- `docs/overview.md` package lines for `internal/lock` and `internal/lock/oslock` (lens code-affected-set, NIT): both lines are still true, and the listing does not enumerate what a package offers.
- Batten waits as a finding of their own (lens code-scope, F2): merged into F4, since it is the same enumeration gap.
- Replaced lock path as a finding of its own (lens code-correctness, F2): merged into F1, since the same function and comment are fixed there.
- Reused pid as a finding of its own (lens code-correctness, F5): merged into F3, since the recorded start time settles it.
