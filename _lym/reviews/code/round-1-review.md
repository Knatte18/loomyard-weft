---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/battencli/wire.go:956
    summary: Every in-process pass calls pauserecord.SetGateSlug, which rewrites the one process-wide pause gate, so concurrent passes and the dobby itself wait under whichever run's pause entry was set last.
    fix: "Stop an in-process pass (c.inProcess != nil) from calling the process-global pauserecord.SetGateSlug in battenCLI.wire. Give the pass its own gate slug in a way that is scoped to the pass, for example a slug carried on the pass's context that the gate's hold reads before it falls back to the installed gate's Geometry.Slug, and make the pass's network git and GitHub calls carry that context. Unverified: how gitexec and the GitHub client reach pauserecord's installed gate, and whether they already take a context the slug can ride on (internal/pauserecord/hold.go holds the gate in the package-level installedGate; its callers were not read). Also unverified: whether the dobby, which runs in the hub root (dobbyengine/start.go:322), has a gate installed at all, since the lym root hook installs it from the cwd through tendercli.InstallNetworkGate and lymcwd.Resolve. When it has none, SetGateSlug does nothing and no pause holds a pass's network calls. A hand pass keeps its call. Add a test row in which two in-process passes of different slugs each read their own slug."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runproc/end.go:268
    summary: Sparing an InProcess record's pid also spares every unregistered process below it, so a cancel's End no longer reaches a pass's unregistered children, such as the bootstrap child that wire.go:1480 starts with exec.Command and no context.
    fix: "A pass blocked in cmd.Run() on such a child ignores its ended context and holds the driver lock past pairteardown.CancelLockWait (2 min), and the cancel then reports busy. Either start the pass's blocking children with exec.CommandContext on the pass's context, so stopOnCancel's stop ends them (start with the bootstrap child at internal/battencli/wire.go:1480), or register each such child with runproc.ChildRecord under the run's slug, so End reaches it. Keep the host pid itself spared. Add an end_test.go row in which a child of the in-process host that a record registers is ended."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go:227
    summary: When a cancel's EndForCancel ends the step loop before the cancel watch fires (up to 30 s), Step returns an error while ctx is still live, and the driver hands back a failure, parking the run and notifying the parent in the middle of the cancel.
    fix: "Before handBackFailure in goDriver.run, also check whether a cancel of the run has begun, for example through a Deps seam batten wires to readCancelLock, and return without settling or handing back when it has. Alternatively, have the in-process pass check its cancel lock once as soon as Step returns an error. Both close the window the summary's open risks name. The seam's name and wiring point in battencli's driver deps are left to the fixer and were not read."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/battencli/inprocess.go:47
    summary: "RunPassInProcess recovers a panic only on its caller's goroutine. A panic in any goroutine a pass starts, including stopOnCancel's watcher, still ends the dobby and every other run, against the goal's \"never the dobby or another run\"."
    fix: "Go cannot recover a panic on a goroutine from another goroutine, so the goal cannot be met in full in one process. Choose: (a) add a deferred recover to every goroutine the batten and shed pass path starts, starting with stopOnCancel's watcher in inprocess.go, and record the remaining gap, goroutines in shared packages, as accepted by the parent; or (b) the parent rules that the goal's containment covers the pass's own goroutine only, as the summary's open risks state."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabriccli/anchordeps.go:503
    summary: dobbyPassInFlight still finds a pass that does not yet hold its driver lock by a live child process of the dobby. An in-process pass has no process of its own, so during its arm and seed phase the anchor-move refusal cannot see it, and the function's doc comment is wrong.
    fix: "In dobbyPassInFlight, also count a pass as in flight when runproc lists an InProcess record of role batten, under any owner, whose PID is one of dobbyPIDs. Also rewrite the doc comment sentence \"A pass that is spawned but does not yet hold its lock is such a process\" to name the in-process record. The window between spawnPass and the pass's registerSeededRun stays uncovered. Name it in the comment, or have the pass register before arming, which was not checked."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/dobbyengine/loop.go:656
    summary: Once a replaced binary is seen, no pass of any run starts until every pass in flight has ended. A pass can run for hours through agent sessions and gates, so one lym install stalls every other run's passes for that long, where detached passes used to survive the re-exec.
    fix: "Choose: (a) accept the stall as the price of an in-process re-exec, and state it in the change description's open risks and in the dobbyengine doc; or (b) bound the hold, for example by letting passes start again once the hold has stood longer than a set time and re-exec only at a moment with no flight, accepting that the re-exec may wait. The decision is the parent's."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The door is called two-way, but the diff adds the in_process key to runproc's on-disk records, which other lym binaries read. An older binary reads an in-process record as a plain batten record with the dobby's pid, and its End would signal the dobby."
    fix: "In _lym/landing/summary.md, change the line to \"**Door:** one-way\", since loom-final-summary-spec.md makes a record format another binary reads one-way. Keep \"**Blast radius:** dobby\"."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Check by hand
    summary: The change description does not name TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym, which the diff edits and no passing verify call ran, among what was not run.
    fix: "Add to the change description's account of what was not run: TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym, run with lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'."
  - id: F9
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/battencli/inprocess.go:47
    summary: "The new behaviours that guard against breakage have no test: DriveVerb releasing the driver lock on a panic, RunPassInProcess turning a panic into exit 2 and removing its record, the binary-replaced hold (passesHeld and the flights condition), and the driver returning on an ended context. The diff adds only one end_test.go row."
    fix: "Add rows to the existing table tests of each package rather than new top-level tests: a DriveVerb row whose run panics, then asserts that the driver lock is free; a dobbyengine loop row with a BinaryReplaced fake reporting true, asserting no SpawnPass call and no CheckBinary call while a flight stands; and a goDriver row whose Step returns after its context is cancelled, asserting no hand-back. Unverified: the names of the existing DriveVerb and goDriver table tests in internal/sheddriver, and whether battencli has a seam to drive RunPassInProcess without a hub fixture. When it has none, cover its panic path through a hubforge-backed test or name the gap."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/passes.go:543
    summary: While passes are held, spawn returns early, but drivePasses clears d.exitsRead at the end of the tick (passes.go:314), so the exit that called for the run's next pass is lost and the run waits for a probe tick once the hold lifts.
    fix: "When spawn returns because d.passesHeld is set, keep the run's owed exit trigger, for example by marking the slug in d.liftPending or a held-trigger set, so the first tick after the hold lifts gives the run its pass. Add a dobbyengine row that asserts the pass starts on the first unheld tick."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbypass.go:531
    summary: spawnPass always passes a nil waitErr, so a non-zero pass that printed no envelope reports empty error text where it used to report the exit status, and passErrorText's waitErr parameter and branch are dead code.
    fix: "Drop the waitErr parameter and its branch from passErrorText. When the text is empty and the code is non-zero, have spawnPass set Error to a fallback naming the exit code, such as fmt.Sprintf(\"the pass exited %d with no error text\", code)."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Figures
    summary: "The figures disagree with their sources and their own arithmetic. The per-pass range is 283 to 313 MiB here but 287 to 313 MiB in the amended note E3. The derived about 2.7 GB is said to cover the passes plus the dobby, yet nine passes at the measured average of about 294 MiB already come to about 2.6 GiB before the 361 MiB dobby."
    fix: "Settle the low end of the per-pass range to the ps reading and use the same number in the summary. Restate the derived figure as nine passes at about 294 MiB each plus the dobby's 361 MiB, about 3.0 GiB across ten processes, still named as derived."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md:25
    summary: The dobby loop's bullet still says it wakes on the exit of a pass it spawned, but the dobby now runs each pass in process.
    fix: "In pattern/PATTERN-daemon-wakeups.md:25, replace \"the exit of a pass it spawned\" with \"the end of a pass it runs\"."
---

### [BLOCKING] An in-process pass rewrites the process-wide pause gate's slug

**Location:** internal/battencli/wire.go:956

**Issue:** `battenCLI.wire` calls `pauserecord.SetGateSlug(slug)`, which swaps the slug of the one gate installed in the process (`internal/pauserecord/hold.go:342`).
In a pass process of its own this was correct.
In the dobby, every concurrent pass and the dobby's own network calls now share that gate, and its slug is whichever pass wired last.
A pause covering run A can hold run B, and can leave A's calls ungated.
The in-process pass also skips the lym root hook that installed a gate for each pass process (`cmd/lym/main.go:263`, `installPauseGate`).
Whether the dobby, started in the hub root, has a gate at all was not settled.

### [MEDIUM] A cancel's End no longer reaches a pass's unregistered children

**Location:** internal/runproc/end.go:268

**Issue:** The host pid is spared, and `planRecords` skips spared pids together with the processes below them.
The bootstrap child at `internal/battencli/wire.go:1480` runs through `cmd.Run()` with no context.
A pass blocked on that child keeps the driver lock until the child ends on its own.

### [MEDIUM] The driver hands back a failure when a cancel ends the loop first

**Location:** internal/sheddriver/drive.go:227

**Issue:** The new `ctx.Err()` check runs only after Step returns.
The cancel watch reads the lock at most every 30 s, so a Step that fails because the cancel ended its loop meets a live context and goes to `handBackFailure`.

### [MEDIUM] Panic containment covers only the pass's own goroutine

**Location:** internal/battencli/inprocess.go:47

**Issue:** The goal asks that a run's panic end that run, never the dobby.
The `stopOnCancel` watcher, and any goroutine the shed and batten code starts, has no recover.
The change description admits this as an open risk, so whether to accept the gap is the parent's call.

### [MEDIUM] The anchor-move check cannot see an in-process pass before it locks

**Location:** internal/fabriccli/anchordeps.go:503

**Issue:** `liveUnsparedChild` looks for a child process of the dobby, and an in-process pass has none before it starts its own children.

### [MEDIUM] A replaced binary stalls every run for as long as the longest pass

**Location:** internal/dobbyengine/loop.go:656

**Issue:** The hold blocks all spawns, starts and resumes from the tick that sees a replaced binary until no flight stands.
A pass runs until its next halt or yield, which can take hours.

### [MEDIUM] The merge danger door is called two-way for a record-format change

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** `runproc.Record` gains `in_process`, and runproc records are read by every lym binary on the machine.
An older binary ending a run's processes would treat the dobby's pid as the batten and signal it.

### [MEDIUM] A changed test left unrun is not named

**Location:** _lym/landing/summary.md#Check by hand

**Issue:** The rubric's changed-tests line names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` as edited and unrun, and the change description does not account for it.

### [MEDIUM] The new guard behaviours have no tests

**Location:** internal/battencli/inprocess.go:47

**Issue:** The driver-lock release on a panic, the pass's panic-to-exit-2 path and its record removal, the binary-replaced hold, and the driver's return on an ended context each guard against a dobby-wide failure, and no test would catch their break.

### [LOW] A held spawn loses its run's exit trigger

**Location:** internal/dobbyengine/passes.go:543

**Issue:** `d.exitsRead` is reset at the end of `drivePasses` (`passes.go:314`), so the trigger the held spawn would have used is gone once the hold lifts.

### [LOW] Pass error text is lost when no envelope is printed

**Location:** internal/beamcli/dobbypass.go:531

**Issue:** The logger and child output that went to the process's stderr no longer reach the tail buffer, and `waitErr` is always nil.

### [LOW] The figures disagree with the note and with their own arithmetic

**Location:** _lym/landing/summary.md#Figures

**Issue:** The low end of the per-pass range (283 vs 287 MiB) differs between the summary and note E3, and the derived nine-run total leaves out the dobby it says it includes.

### [NIT] A stale wording in PATTERN-daemon-wakeups

**Location:** pattern/PATTERN-daemon-wakeups.md:25

**Issue:** The bullet still describes a spawned pass.

## Rejected

- The cancel watch's 30 s ceiling against the cancel's lock wait: `takeBattenLocks` waits `pairteardown.CancelLockWait`, 2 min (`internal/pairteardown/loop.go:21`), which leaves room for the watch and the unwind, so this is not a defect.
- Locks shared by passes in one process: `internal/lock/oslock` uses flock on a separate open file per acquire, so two passes, or a pass and the dobby, still exclude each other within the process.
- Readers of batten records (`fabriccli` BattenLive and HubBattenLive, `pairteardown` skip and teardown, `tenderengine.orphanOwner`) read role and liveness only, and an in-process record reads the same to them.
- The note E3 amendment the ruling asks for: `lym board get dobby-pass-wave-followup-004f87` shows the after-figure request in its body.
