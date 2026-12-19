---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/innerrun_resumestop.go#resumeRestep
    summary: A second beam stop of a re-stepped child at the same row is never re-stepped, because the once-per-halt key repeats and the spawned flag is never cleared.
    fix: "Make each resume stop its own halt for the re-step. First, clear p.resume whenever a check reads the child out of a failed resume stop, including in runningStep and on the state change checkChild ends on, not only inside resumeRestep. Second, since the dobby gives no pass while the child is driving, so no check may see it running between two stops, tell two stops at one restepStopKey apart by a value each WriteFailedStop write changes. The candidate is the child status file's modification time at the halt (w.baseline): store it in resumeRestepWatch and memoryResumeRestep as a new field, and start a fresh watch when it differs. HaltQuiet then has to read the resume watch as owed when that time differs from the child status file's current one. Unverified: whether childHaltQuiet in internal/battencli/dobbyreads.go can hand HaltQuiet that time (judgeRun holds childModified), and whether any writer rewrites a failed status file without a new stop. In internal/battenshed/innerrun_halted_test.go, OncePerHaltAndAcrossARestart asserts the defect: its second h.call re-halts at the same key after the harness read the child running, and it asserts spawns stays 1. Change that assertion to want 2. Keep a no-respawn check only for a fresh producer over an unchanged status file, with no running read between."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/innerrun_resumestop.go#resumeRestep
    summary: An llm-driven child whose driver strand reported the dead loop and parked stays live, so driverAtWork never lets the re-step spawn. The dobby then gives a useless pass at every notice probe for the whole halt.
    fix: "In resumeRestep, stop waiting on a live or retiring driver strand. Wait only while the child's run lock or driver lock is held, and otherwise spawn. The bootstrap handles both strand states: lym loom start resumes a parked live driver through its parkedLive branch, replaces a retiring strand (internal/loomcli/start.go:359-366), and refuses an unparked or busy driver with StartNotParkedKind or StartDriverBusyKind, which reach resumeRestep as ErrChildNotParked or ErrChildDriverBusy. Count those refusals toward resumeRestepAttemptCap as now. Back the next check off as binaryRestep does (interval doubling from the notice probe up to a ceiling), so a wait that does not end gives the dobby fewer passes over time. Update the resumeRestep doc and the summary's What changes and Design decisions bullets to match. In TestInnerRun_ResumeStopRestepsAFailedChild, change LiveDriverStrandDoesNot to a row that spawns once, and add a held run lock row that spawns nothing. Unverified: whether a parked llm driver resumed by lym loom start re-steps a failed resume stop. contracts/stencils/shed/shed-template-driver.md names no resume_stop rule (lines 80 and 109 name deliberate_stop only). If it does not re-step, the stencil needs a rule that re-steps such a stop, and that is a stencil change for this diff to make."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/battenshed/innerrun_resumestop.go#resumeRestep
    summary: The doc says a spawn refused as owned elsewhere pauses the run, but ownedElsewhere pauses nothing and only holds the run.
    fix: "In resumeRestep's doc comment, replace the clause and a spawn refused as owned elsewhere pauses the run with and a spawn refused as owned elsewhere holds the run for the owner, as ownedElsewhere does (internal/battenshed/innerrun_owner.go:113-114)."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:171
    summary: The resume_stop contract still names the Go driver as the only one that re-steps such a run. It does not say that batten now reads the failed status's error clause and re-steps on it.
    fix: "In the resume_stop section of contracts/specs/loom-status-spec.md, after the line The run is still written failed, and the Go driver re-steps it., add two sentences. The first: the failed status's error carries the clause interrupted (loop-ended-by-lym-for-resume). The second: batten's Run-Shed row reads that clause and re-steps a failed child left so, once per stop."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description does not name TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet among the tests left unrun, though the diff edits its ratchet and the latest passing verify call did not run it.
    fix: "Add a line to _lym/landing/summary.md's To check by hand section, or a section stating what was not run. It names TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym and the call that runs it, word for word: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'"
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/battenshed/innerrun_resumestop.go#resumeRestep
    summary: The board entry asks to fix a run left halted wrongly, but no commit in the range carries a Root-Cause trailer naming the defect.
    fix: "Add a new commit, not an amend, whose message carries the trailer Root-Cause: batten's halted arm re-stepped no failed child, so a resumable lym loop end that a caller outside a Go driver reported first left the run halted with no driver to re-step it."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: internal/battenshed/innerrun_halted_test.go#TestInnerRun_ResumeStopRestepsAFailedChild
    summary: The before-revive ordering decides whether a dead-strand child is re-stepped at all, yet no test would catch it reversed. The DeadDriverStrandIsReplaced row's fake revive leaves the strand dead, so the row passes either way.
    fix: "In the DeadDriverStrandIsReplaced row, wire the harness's ReviveStrands seam so a revive turns h.strand to ChildDriverLive and counts the revives. Assert that spawns is 1 and that revives is 0 after h.call(6). Unverified: that newInnerRunDeps exposes ReviveStrands for the harness to replace, which its use in reviveDeadDriver implies. Also unverified: that the row fails when the revive call in haltedStep is moved above resumeRestep."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius battenshed names less than the diff can break: a wrong re-step spawns drivers in task worktrees, and HaltQuiet decides how often the dobby gives passes to halted runs."
    fix: "In _lym/landing/summary.md's Merge danger section, change the line **Blast radius:** battenshed to **Blast radius:** runs"
---

### [BLOCKING] A second resume stop at the same row is never re-stepped

**Location:** `internal/battenshed/innerrun_resumestop.go#resumeRestep`

**Issue:** The re-step's halt key is `restepStopKey`: state, row and history length (`innerrun_binaryrestep.go:51`).
`WriteFailedStop` appends no history entry (`internal/shedengine/failedstop.go`), and a step interrupted in flight appends none either.
So a re-stepped child that a later beam stop interrupts on the same row fails under the same key.
`p.resume` is cleared only inside `resumeRestep`, which only `haltedStep` calls, so `spawned=true` survives any pass that sees the child running.
The run then stays halted, which is the gap the board entry asks to close.
The board entry asks for the re-step "as the driver's resume_stop row does", and that row has no such limit: a resume re-step counts toward no re-step cap (`internal/sheddriver/driverules.go:274`, `:307`).
The test `OncePerHaltAndAcrossARestart` pins the defect as intended.
Its harness's `call` ends each call by reading the child running and then halts it again at the same key, and the test asserts that spawns stays 1.
The summary's Design decisions bullet ("the next stop at the same halt finds the spawn already made") describes the same behaviour as limited to an unwritten envelope, but it applies to every second stop at one row.

### [BLOCKING] A live parked llm driver strand blocks the re-step forever

**Location:** `internal/battenshed/innerrun_resumestop.go#resumeRestep`

**Issue:** The summary names the case the goal describes: a caller outside a Go driver, "such as an llm driver's step", reports the dead loop.
That driver strand is still live afterwards: `BeamDown` ends only the dobby and the orch (`internal/orchcli/stop.go`), and the llm driver parks after the failed stop.
`driverAtWork` counts a live or retiring strand as a driver at work (`innerrun.go:649`), so `resumeRestep` returns without spawning at every due check.
That wait spends no attempt, and `nextAt` moves one notice probe ahead each time.
So `HaltQuiet` reads false at every probe (`innerrun_haltquiet.go:84`), and the dobby gives a batten pass that does nothing every notice probe for as long as the halt lasts.
The bootstrap already handles both strand states: `lym loom start` resumes a parked live driver and replaces a retiring strand (`internal/loomcli/start.go:359-366` and its `parkedLive` branch).
The Warn line's `refused_as_not_parked` and `refused_as_busy` fields can arise only over a live strand, which this guard rules out.
A dead strand that a refused spawn leaves behind ends up in the same place.
The revive later in that check can turn the strand live, and the re-step then waits on it with no end.

### [LOW] The resumeRestep doc says an owned-elsewhere refusal pauses the run

**Location:** `internal/battenshed/innerrun_resumestop.go#resumeRestep`

**Issue:** `ownedElsewhere`'s own doc says "It pauses nothing: the run is held" (`internal/battenshed/innerrun_owner.go:113-114`).
The new doc comment states the opposite.

### [LOW] The status spec's resume_stop section does not name batten's reading

**Location:** `contracts/specs/loom-status-spec.md:171`

**Issue:** `ResumeStopFailure` makes the cause clause of a failed status's error into a read contract.
The spec still reads "The run is still written failed, and the Go driver re-steps it.", so it names neither the clause nor batten's re-step.

### [LOW] A changed test left unrun is not named in the change description

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric's Changed tests left unrun section names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose ratchet entry the diff lowers from 1271 to 1225.
The change description gives no account of what was not run.
`wc -l` reads `innerrun.go` at 1225 lines, so the entry matches, but the test itself has not been run on this tree.

### [LOW] No Root-Cause trailer

**Location:** `internal/battenshed/innerrun_resumestop.go#resumeRestep`

**Issue:** The board entry describes a run left halted that should be re-stepped, a defect the earlier run accepted as a gap.
The answer key is a decision record alone, and neither commit in the range (`aa780ede`, `ce43b618`) carries a `Root-Cause:` trailer.

### [LOW] The before-revive ordering is untested

**Location:** `internal/battenshed/innerrun_halted_test.go#TestInnerRun_ResumeStopRestepsAFailedChild`

**Issue:** The summary states that "no revive runs first" for a dead driver strand, and the ordering matters.
A revive that runs first turns the strand live, and then the re-step never spawns.
The `DeadDriverStrandIsReplaced` row's fake revive leaves `h.strand` dead, so the row passes whichever order `haltedStep` uses.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The diff's code lives in battenshed, but a wrong re-step spawns a run's driver through `lym loom start` in the task worktree.
`HaltQuiet` also sets how often the dobby gives passes to every halted run, and F2 shows a wrong reading there giving a pass every probe.
The door call `two-way` holds.
The new `resume_restep` key is read through `internal/state`, which tolerates an unknown key, and the diff deletes no data and pushes nothing.

## Rejected

- `ResumeStopFailure` matching other failures' text: the clause is rendered only by `interruptedError` with `ResumeStopCause`, and the deliberate cause renders `interrupted (loop-ended-by-lym)`, which does not hold the `-for-resume)` suffix. No other writer of a failed status was found to embed it.
- Both re-steps spawning for one halt: a successful resume spawn returns before `binaryRestep`, and a refused one cannot double-spawn a working driver. A later binary re-step at the same halt is gated on a new build, as intended.
- Skipping the revive and notices on a spawning check: `noticeStep` runs before `runArm` in `check`, so the notices still go, and the bootstrap starts a fresh driver in place of a revive.
