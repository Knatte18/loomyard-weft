---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D4
    summary: "A dobby other than the one that started the reflection cannot settle it. Its shuttle runner is bound to its own worktree, so `StopStrand` silently stops nothing and the usage-limit read fails. The attempt directories and report sit under the starter's `.lym`. A settle from another dobby can therefore clear the record while the agent still runs, and a second agent then starts over the same notes."
    fix: "In D4, have the record also name the starter dobby's worktree. Replace the sentence that any dobby settles it with this rule. A dobby whose worktree is not the one the record names never stops, extends or clears that reflection while that worktree exists; it skips the step for the tick and releases the lock. The starter's own dobby settles it as D4 describes. When the named worktree is gone, any dobby clears the record and keeps every note. Add that `exitWorktreeGone` (`internal/dobbyengine/loop.go`) also stops a reflection agent the exiting dobby started, as it does the tidy and describer agents. Unverified: that a beam worktree's teardown ends its reed session and with it the agent's strand; I did not read the teardown path. In the Bound, replace 'the next tick of any dobby on the machine settles it' with the starter-owns rule. In acceptance criterion 3, add one row to the same `dobbyengine` test: a dobby that is not the starter, with the starter's worktree present, leaves the record alone."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#Constraints
    summary: "`PATTERN-run-records` says a run's friction note has one writer, `internal/friction`. D2 has `battenshed`'s Land write the run's notes into the hub friction directory. The Constraints amend only the capture rule's wording and leave this second writer unstated."
    fix: "In D2, state that the hand-off copy is a function of `internal/friction`. `battencli` wires it into `Land` as a seam on `LandDeps`, so the copy keeps the one writer. In the Constraints' `PATTERN-run-records` bullet, add that the background names that `internal/friction` function as the writer of the hub directory's copies. If the writer chooses instead to keep the copy in `battenshed`, the bullet must state that the background adds Land's hand-off copy as a second writer of friction notes. That is an edit to the overview line's one-writer list, so the bullet must also stop saying the overview line is unchanged."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D4
    summary: "D4 says `frictionengine` keeps the note scan, but `scanNotes` reads only top-level `*.md` files and skips directories. It finds nothing in a `runs/<slug>/` layout. D4's trigger counts run subdirectories, D5's prompt groups notes by slug, and D4 never says the attempt directory keeps the per-slug layout."
    fix: "In D4, replace 'keeps the prompt, the spec and the note scan' with this. `frictionengine` gains a scan of the `runs/<slug>/` layout that returns each note with its slug. D4's count of run subdirectories holding notes, the covered-notes list and the prompt's grouped note list all read that scan. Also state that the attempt directory keeps the same `runs/<slug>/` layout, so the agent learns each note's slug from its path. In D5, say that the stencil's note list is that grouped scan, one heading per slug."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D4
    summary: "D4 writes the record naming the strand and then starts the agent, yet it says a record that cannot be written stops the strand, which only works if the record is written after the start. Written after the start, a crash between the two leaves an agent filing issues that no record names. The next tick then starts a second one, which contradicts the Rationale's 'keeps today's crash-safe settle'."
    fix: "In D4's start bullet, order the steps like this. Copy the notes into the attempt directory. Write the record with the covered notes, the attempt directory, the report path and the deadline. Start the agent. Then add the strand's GUID to the record, and if that update fails, stop the strand. Add a rule for a record with no strand. If its report exists, it settles as any report does. If its deadline has passed, it is cleared and keeps every note. Otherwise it waits. An agent that started before a crash then still writes to the recorded report path, and no second agent starts. Keep the Rationale's crash-safe claim only with this order."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D4
    summary: "A reflection whose `lym selfreport create` fails ends with no report, per the stencil's Step 4. D4 clears the record at the deadline, and the count still meets `reflect_every`, so the next tick starts again at once. Every issue filed before the failure is filed again each `loom.friction.timeout_min` for as long as the failure lasts. The Bound compares this to today, but today retries only when a run resumes."
    fix: "In D4, add a retry bound. A record cleared at its deadline leaves a failed-attempt count and a next-start time in the hub directory's state beside the record, read and rewritten through `internal/state`. The next reflection waits until that time, which doubles from `loom.friction.timeout_min` on each failed attempt up to a cap of 24 hours, and a report resets both. The dobby line names the failed attempt and the next start. Reword the Bound to say that each failed attempt may file again what it filed before it failed, and that the backoff bounds how often."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D2
    summary: "Land waits for the hub friction lock with no bound and no pause check. D4's step holds that lock while it stops strands, copies notes and calls the shuttle `Start`, which returns only once the agent runs. `Call` takes the hub land lock first, so a hand-off placed after it holds every other landing of the hub while it waits."
    fix: "In D2, state that the hand-off runs before `acquireLandLock`, outside the land lock. Its wait polls the friction lock with the same doubling interval and pause check `acquireLandLock` uses (`internal/battenshed/land.go`). It gives up after a fixed bound, such as 10 minutes, with a warning that the notes were not handed on, and never stands the row Stuck. In D4, have the step release the lock once the record is written and before it calls `Start`, so the lock covers only file work. With F4's order, the record alone keeps a second reflection from starting. Replace 'the dobby holds that lock only for one tick's step' with what the lock now covers."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D2
    summary: "The hand-off mark is cleared only at a fresh seed, and a goto keeps it. After a goto back to `Run-Shed`, the re-run child's new notes are never handed on. A crash after some renames but before the mark makes the resume copy them again under non-clobbering suffixes, and a leftover temp-named file keeps its run subdirectory from ever being removed."
    fix: "In D2, make the mark the list of note file names already handed on, with each name added right after its rename. `Land` then copies only live notes the list lacks, which covers a goto's re-run child, and a crash resume repeats no copy. Drop the non-clobbering suffix rule, since a name is copied once. State that the hand-off removes leftover temp-named files in the slug's run subdirectory before it copies, and that D4's settle also removes a run subdirectory that holds only temp-named files. Reword the Bound: a lost mark can still hand notes on twice, and a goto no longer skips any."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D6
    summary: "The window-closed predicate's clause 'or `Close-Window` is in its history' reads a run sent back by `lym batten goto` to `Run-Shed` or earlier as closed, because `shedengine.Goto` only appends to history. `reopenWindow` then opens no window while the agents work again."
    fix: "In D6, drop the history clause. The predicate is that `batten.close_window` is on and the run's current row is `Close-Window` or a later row (`Land`, `Worktree-Teardown`). In acceptance criterion 5, add a row to the same `battencli` test: a status whose history holds `Close-Window` and whose current row is `Run-Shed` after a goto still gets the reopen."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 rests on a detached `lym reed attach` exiting 0, cited as pinned by a tmux-tier test, but that test is a criterion not yet written. No existing test pins it, and `internal/termwindow/termwindow.go` claims it in prose only. On native Windows the multiplexer is psmux, and `detach-client` is in neither probe list in `internal/reedengine/probe.go`. Neither psmux's detach exit status nor the Windows Terminal `closeOnExit` result is recorded."
    fix: "In D6, replace 'which the tmux-tier test pins' with the observed result and its pin: tmux's documented behaviour that `detach-client` makes `attach-session` exit 0, cited from tmux(1), or a recorded tmux-tier run of the criterion's test with its output. For native Windows, state that psmux's `detach-client` and its exit status are unverified. Add `detach-client` to reed's optional subcommands, so a multiplexer lacking it logs a warning and `lym reed detach` does nothing there. State that on native Windows the window may stay open until teardown, as today. Drop the `closeOnExit` sentence unless its default value is cited from the Windows Terminal documentation."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D6
    summary: "`lym reed detach` detaches every client attached to the task session. On the hub-wide reed server that includes the operator's own terminal, and a client that switched into the task session from the orch's session through reed's `switch-client` binding. Detaching such a client ends its whole attach and can close the operator's orch window. The Bound states none of this."
    fix: "In D6's Bound, state what the verb can now let happen. Every client viewing the task session is detached, including an operator's own terminal and a client switched in from another session, and a switched-in client loses its whole attach, which closes its window. Bound it by the row's place: the verb runs only from `Close-Window`, after `Run-Shed` is Done, when no agent of the run is working. State in `lym reed detach`'s help criterion that it detaches the operator's terminals too."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D2
    summary: "'A first step, before the prime pull' does not place the hand-off in `Call`. `Call` returns early for a child that landed no code and skips the pull when the parent branch is not the prime's, so a copy placed just before the pull never runs for those runs. That contradicts D2's rationale that Land runs for every run whose `Run-Shed` returned Done."
    fix: "In D2, replace 'a first step, before the prime pull' with this placement: the hand-off runs first in `Call`, before the land lock and the landing check (see F6), so it runs for every run that reaches `Land`, whether or not it landed code."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 has `lym machine start`'s window opening read the window-closed predicate, but `openWindows` opens windows only for the prime and beam worktrees it started, never for a task pair. The clause guards nothing and misstates the existing path."
    fix: "In D6, drop `lym machine start` from the sentence about who reads the predicate, so it reads that `reopenWindow` reads it and opens no window for such a run."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D1
    summary: "D1's Rationale says a deploy makes every in-flight run resume under the new code. A live loom Go driver and an in-flight batten pass keep their old code until they exit. An old batten pass that walks into `Land` after its child ran the new stub hands nothing on, so that run's notes are never reflected. The record lists neither case."
    fix: "Reword D1's Rationale to say that a live loom driver and a batten pass in flight keep the old code until they exit. An old loom driver runs the old reflection, which is harmless. In Open risks, add: an old-binary batten pass that walks `Land` after its child ran the stub hands no notes on, and they stay only in the run's records archive. Unverified: whether one batten pass walks from `Run-Shed` straight into `Land` in the same process; I did not read the pass loop that far. If it does not, drop the Open risks line."
---

The review is judged against the rubric and the board entry, with the four lenses' reports consolidated.
Every focus entry was driven, and each verdict is stated below.

### [BLOCKING] Another dobby cannot settle a reflection it did not start

**Location:** `_lym/discussion/decision-record.md` D4, Bound and the settle bullet.
**Issue:** `runnerAgentShuttle` (`internal/beamcli/dobbyagents.go`) is built over its own dobby's worktree.
`Runner.StopStrand` calls `FindRun` under that anchor (`internal/shuttleengine/rundir.go:386`), and run directories are worktree-local.
When the run is not found, it falls back to `removeStrandIfPresent`, which returns nil for a strand its own reed state does not track (`internal/shuttleengine/stop.go:287-295`).
`UsageLimitWaitWithin` errors for the same reason, and `agentDeadline` then keeps the bare deadline (`internal/dobbyengine/tidy.go:53-60`).
So a dobby that wins the lock can clear the record on an unextended deadline while the starter's agent is still running, and then start a second agent over the same notes.
That breaks the one-in-flight bound and files issues twice.
When the starter's beam worktree goes away, its attempt directory and report go with it, and `exitWorktreeGone` (`internal/dobbyengine/loop.go:722-748`) stops only the tidy and describer agents.
This settles focus entry 2: one hub friction lock bounds starts but not settles, because the strand, run directory and attempt directories belong to the starter.

### [BLOCKING] Land's copy is a second writer of friction notes

**Location:** `_lym/discussion/decision-record.md` Constraints, and D2.
**Issue:** `PATTERN-run-records` states the declared one-writer rule: a run's friction note has one writer, `internal/friction`.
D2 has `battenshed`'s `Land` write copies of the run's notes into the hub friction directory.
The Constraints reword only the capture rule's background and say the overview line is unchanged, so the second writer is neither routed through `internal/friction` nor admitted in the background.

### [MEDIUM] The note scan cannot read the per-run layout

**Location:** `_lym/discussion/decision-record.md` D4, last paragraph, and D5.
**Issue:** `scanNotes` (`internal/frictionengine/reflect.go:228-257`) skips every directory entry.
D3's `runs/<slug>/` layout, D4's count of run subdirectories and D5's grouping by slug all need a scan that reads subdirectories, and D4 says the scan is kept unchanged.

### [MEDIUM] The record and start order contradicts itself and loses crash safety

**Location:** `_lym/discussion/decision-record.md` D4, second bullet and Rationale.
**Issue:** The strand GUID exists only once `Start` returns, and D4's fallback copies `spawnTidy`, which writes after the start (`internal/dobbyengine/tidy.go:315-326`).
Today's `Reflect` writes its record before the spawn (`internal/frictionengine/reflect.go:165-177`), which the Rationale claims to keep.
This settles part of focus entry 1: a start that fails after the record is written is safe only with the record written first.

### [MEDIUM] A failed filing retries without a bound

**Location:** `_lym/discussion/decision-record.md` D4 Bound.
**Issue:** The stencil's Step 4 ends a failed `lym selfreport create` with no report.
D4 then waits out the deadline, keeps the notes, and the count trigger restarts at once, filing earlier issues again on every cycle.
This also settles focus entry 1: 'When the report file exists' does match today's clean report, since the agent writes the report only after every filing.
A partial filing therefore leaves no report, the notes are kept, and they are refiled, which the record does not bound.
An agent that exits with no report holds the reflection until its deadline, as the board tidy does.

### [MEDIUM] Land's wait on the friction lock is unbounded and may sit under the land lock

**Location:** `_lym/discussion/decision-record.md` D2.
**Issue:** D4's step holds the lock through `StopStrand` and a shuttle `Start` that returns only once the agent runs.
D2's wait has no bound and no pause check, unlike `acquireLandLock` (`internal/battenshed/land.go:442-475`).
`Call` takes the land lock before any step (`internal/battenshed/land.go:202-216`).
This settles focus entry 3: the claim that the lock is held only briefly does not hold, and the wait is not bounded.

### [MEDIUM] The hand-off mark survives a goto and a partial copy

**Location:** `_lym/discussion/decision-record.md` D2, mark and rename sentences.
**Issue:** `ClearRunMarkers` runs only at a fresh seed (`internal/battencli/arm.go`, `seedAbsentStatus`), and `shedengine.Goto` appends to the history and clears no marker (`internal/shedengine/goto.go:168`).
A crash between the renames and the mark write re-copies notes under new suffixes and can leave a temp-named file that keeps its run subdirectory from being removed.
This settles the rest of focus entry 3: the rename gives each file an atomic place, but the run's hand-off as a whole is not defined after a crash.

### [MEDIUM] The window-closed predicate misreads a goto back

**Location:** `_lym/discussion/decision-record.md` D6, predicate sentence.
**Issue:** Goto only appends to the history, so 'Close-Window is in its history' stays true after a goto back to `Run-Shed`.
This settles focus entry 6.
The predicate holds for a plain resume.
It holds for a failed or overridden `Close-Window` command, where the window stays open and no reopen is needed.
It holds for a run that never had `Open-Window`, since `pastOpenWindow` already opens nothing for it.
It breaks for a goto back to an earlier row.
Every path that reopens a task window, `reopenWindow` from `battenPreRun`, reads it.
The D6 rationale that a window left open closes at teardown holds through `termwindow`'s removed-worktree wait.

### [MEDIUM] The attach exit status and the Windows case are not pinned

**Location:** `_lym/discussion/decision-record.md` D6, the 'exits 0' sentence.
**Issue:** The cited pin is an acceptance criterion not yet written, and no existing test runs `detach-client` against `lym reed attach`.
psmux is not probed for `detach-client` (`internal/reedengine/probe.go`), and the `closeOnExit` result on native Windows is not recorded.
This settles the first half of focus entry 5.

### [MEDIUM] Detaching every client reaches the operator's own terminals

**Location:** `_lym/discussion/decision-record.md` D6 Bound.
**Issue:** The reed server is hub-wide with one session per worktree, and reed binds `switch-client`.
So 'every client' includes an operator terminal that switched into the task session, and detaching it ends that terminal's whole attach.
This settles the second half of focus entry 5.

### [LOW] D2's place in Land skips runs that land no code

**Location:** `_lym/discussion/decision-record.md` D2, first sentence.
**Issue:** `Call` returns early for a child that landed no code (`internal/battenshed/land.go:218-228`) and skips the pull for a parent branch that is not the prime's (`land.go:243-245`), so a copy placed 'before the prime pull' misses both.

### [LOW] `lym machine start` opens no task window

**Location:** `_lym/discussion/decision-record.md` D6, the sentence naming the predicate's readers.
**Issue:** `openWindows` (`internal/machinecli/start.go:368-410`) opens windows only for the prime and beam worktrees it started.

### [LOW] D1's deploy rationale ignores live processes

**Location:** `_lym/discussion/decision-record.md` D1 Rationale.
**Issue:** This settles focus entry 4, case by case.
- A batten pass is one process per pass (`internal/battenshed/doc.go`), and the dobby re-execs onto a new binary between ticks, so the new recipe reaches every later pass.
- A status at `Land` resumes at `Land`, and one past `Run-Shed` goes on to `Close-Window`.
- A live loom Go driver keeps the old reflection, which archives its notes, so Land hands nothing on twice.
- An old reflection killed after filing is the Open risk already listed.
- One case is left out: an old batten pass that walks into `Land` after its child ran the stub hands no notes on.
- Every run still resumes and ends, which meets the Goal.
