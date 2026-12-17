---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/runproc/end.go:269
    summary: "An end sequence signals every process below the records it ends but writes a notice only beside those records, so a step loop that lym ends as a descendant marks its sender as outside lym and halts as interrupted."
    fix: "In `ender.end`, build the plan first (`units := planRecords(todo, stats, skip)`), then, before `runUnits`, write an EndNotice for every member of every unit as well as for every record in `todo`, keyed by the member's pid and start time. Write a member's notice under the owner being ended, and also under each other owner in `dir` whose live record holds the same pid and start time; `e.recordLister().owners(dir)` in record.go lists those records for this package. The notice under the ended owner serves a loop its keeper's record reaches before the loop has registered; the one under the other owner serves a loop below another owner's record, such as a batten loop below a dobby. `lister.list` prunes a notice only with a record, so after the passes remove, through `removeEndNotice`, each notice written for a member that has no record under that owner, once the member is gone. Add two rows to `TestEnd` in internal/runproc/end_test.go: a loop registered under a second owner below a record that is ended by role `RoleDobby`, and an unregistered descendant; both must hold a notice naming the caller at the first signal. The test's `records` all register under `slug`, so the first row needs a field for the second owner. Update the comments on `End`, `EndNotice` and `ReadOwnEndNotice`, the package doc, and the notice bullet and the design decision on a missing notice in _lym/landing/summary.md to say that descendants get a notice too."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/sheddriver/driverules.go:337
    summary: "A live Go driver re-steps a deliberate stop at any row under the reinvoke policy, since it never reads `deliberate_stop`, so the claim that no driver restarts the loop does not hold."
    fix: "In internal/sheddriver/driverules.go decode `deliberate_stop` from the loop object into a new `DeliberateStop bool` field of `Stop`, and add a case to `decideDrive` right after the paused case, ahead of the build hand-over and the reinvoke rule, that returns `driveActionHandBack` for `stop.DeliberateStop`. Cover it with one row in `TestDecideDrive` (interrupted, reinvoke, deliberate, repair count 0: hand back) and the key in the interrupted row of `TestParseDriveStop`. In internal/shedverbs/loopenvelope.go make `interruptedError` return, for the cause `DeliberateStopCause`, a way forward that says lym ended the loop on purpose and that `lym shed step <run-id> --until-stop` is re-run only when the run is meant to go on; update the `wantError` literal of the deliberate row in internal/shedverbs/loopwait_test.go. In contracts/stencils/shed/shed-template-driver.md add a stop marked `deliberate_stop` to the never re-launch list under `## Re-launching`, and hand it back under `## Error and interrupted stops`. Unverified: whether a `Stop` built from a status file, which carries no loop object, can reach `decideDrive` for such a run."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedverbs/loopwait.go:618
    summary: "A pair's session end, a teardown lym runs on purpose, still stops as `loop-exited` with no `deliberate_stop`, against the parent's decision and the new constant's own comment."
    fix: "In the `if teardown` branch of `deadLoopStop` set `cause = DeliberateStopCause`. Two subtests of `TestUntilStop_DeadLoopStopsLoopExited` in internal/shedverbs/loopwait_test.go check a teardown mark through `assertLoopExited`, which expects `loop-exited` and no `deliberate_stop`: the one named `the teardown's mark stops every invocation the same way and stays` and the one on a waiter that read a held lock with no pid file. Give the helper the expected cause as a parameter, so these two expect `loop-ended-by-lym` and `deliberate_stop: true` while its other callers keep their checks. Extend the comment of `deadLoopStop` and the dead-loop paragraph of internal/shedverbs/doc.go to say that the teardown's mark is a deliberate stop too."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/shedverbs/loop_unix_integration_test.go:28
    summary: "No test covers the path from a real end sequence to a deliberate halt, so a notice written under an owner or key the loop does not read would pass every test."
    fix: "Make `TestLoopIntegration_ChildTreeDiesWithLoop` a table of two rows over the same set-up, so no new test function is added. The existing row keeps `syscall.Kill` and the outside-sender mark. The new row ends the loop with `runproc.End` on a record directory under the test's dir, with the test's pid as the caller, and expects the error to name `loop-ended-by-lym`, `loop.deliberate_stop` to be true and the detail to name the test's pid. For that row the helper process's spec, built by `helperSpec` in internal/shedverbs/loop_integration_test.go, sets `Loop.OnStart` to `runproc.Register` of `runproc.SelfRecord(runproc.RoleLoop)` and `Loop.EndedBy` to `runproc.ReadOwnEndNotice` on that directory. `runproc.End` also ends the step tree, so this row must not assert that the second waiter killed a step tree still running. The import allowlist of internal/shedverbs reads production files only, by the comment of `scankit.AssertImportAllowlist`. Unverified: that a test file of internal/shedverbs may import internal/runproc without an import cycle, and that the new row fails when the notice is not written."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shedverbs/loopwait.go:678
    summary: "The stop of a loop that exited before it recorded itself always takes the cause `loop-exited`, even when the loop log marks a lym end as the sender."
    fix: "In `loopExitedEarlyStop` pass `DeliberateStopCause` to `loopExitStop` when `loopEndedByLym(spec.Loop.LogPath, loopID)` is true, and `loopExitedCause` otherwise, and say so in its comment. The case arises once F1's notice reaches a loop that has not registered yet."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/stops.go:158
    summary: "The run report counts a deliberate stop in its failure tally, though the entry asks that a deliberate stop is not reported as a failure."
    fix: "In `noteStop` leave `Failure` empty when `held.note.Anomaly` equals `string(loomengine.AnomalyDeliberateStop)`; the file already imports `loomengine`, and the tally loop skips an empty `Failure`. Say in the comment of `Stop` and in the halt paragraph of internal/reportengine/doc.go that a deliberate stop is a stop of its own class and no failure."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:65
    summary: "The change description names `shedverbs` as the blast radius, but the diff also adds a locked file write ahead of the signals of every process end lym runs."
    fix: "Set the `**Blast radius:**` line to `runs`, one word that covers both a wrong halt and a cancel, teardown or reap whose end sequence breaks."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/runproc/doc.go:40
    summary: "The notice sentences split the package doc's account of `End`, so `It then sends SIGTERM` now follows a sentence about `Remove`."
    fix: "Keep only the sentence that End writes an EndNotice before its first signal at this place, so `It then sends SIGTERM` follows it. Move the sentences on what the notice names, on `ReadOwnEndNotice`, on a signal with no notice and on the pruning by List and Remove to after the sentence that names SurvivorsError."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedverbs/loopwait_test.go:656
    summary: "The row LoopExitMarksAndStderr_OnlyTheDeadLoopsLines still feeds a signal mark with no sender clause, a form the loop no longer writes."
    fix: "Put the outside-sender clause, as a literal, between `received signal terminated` and ` and ends without an envelope` in both the row's `loopLog` and its `wantCause`."
---

# Code review, round 1

The change does what the amended entry asks for a loop whose own record an end selects.
The notice is written before the signal, the mark names the sender, and the halt is classed `deliberate-stop` with the run left `failed`.
It fails for a loop that the same end sequence reaches as a descendant: there the halt denies that lym sent the signal.

`lym gate test` over `runproc`, `shedverbs`, `loomcli`, `loomengine`, `battencli` and `cmd/lym` passed at tier0, with 4457 passed, 0 failed and 113 skipped.
No tier1 test was run, and F1 to F3 come from reading the code and its existing test rows, not from a driven run.

### [BLOCKING] A loop that lym ends as a descendant is marked as ended from outside lym

**Location:** internal/runproc/end.go:269

**Issue:** The notice loop covers `todo`, the selected records of the one owner being ended.
`planRecords` also signals every process below those records, whatever owner they registered under;
the `TestEnd` row `ending one role leaves the other roles and the processes below them alone` pins `term pid 73` for a process below a dobby.

A concrete path:

1. A dobby starts each `lym batten run <slug>` pass as its child.
   `spawnPass` in `internal/beamcli/dobbydeps.go` uses `proc.Detach`, which only sets a new session.
2. The pass runs the waiter in process (`driverStep` in `internal/battencli/drive.go`).
   The waiter starts the keeper, and the keeper starts the loop.
3. `lym` ends the dobby with `runproc.EndRole(…, RoleDobby, …)`, from `internal/orchcli/cli.go:394` or `stopBeamDobby` in `internal/loomcli/pawlwiring.go`.
4. The loop gets SIGTERM and reads its notice under its own slug, where none was written.
   It marks `from a sender outside lym's ends of the run's processes, as the host, the operator or a stray kill,`.

One such end reaches the batten loops of every run below that dobby, and each halts as `loop-exited` with a false sender.
The entry asks that the halt names the cause where lym itself stops a loop.
This is not shown to be what happened on 2026-12-16: the change description says the drivers were not signalled then, and this path signals them.

The same gap covers a loop signalled through its keeper's record before `OnStart` registers it, since `runLoop` arms its signals first.

### [MEDIUM] A live driver re-steps a deliberate stop

**Location:** internal/sheddriver/driverules.go:337

**Issue:** The parent's decision keeps the state `failed` "so no driver restarts a loop lym meant to end".
`decideDrive` does not hold back on `failed`: it re-steps an `interrupted` stop under the reinvoke policy while the repair cap allows.
Every loom row but `Weave` has that policy, and so has batten's Run-Shed.
`parseDriveStop` does not decode `deliberate_stop`, and the stop's own way forward says to re-run the step.
The claims in `internal/shedverbs/doc.go`, `internal/loomcli/doc.go` and the change description are therefore wrong for a driver that outlives the end.
An end of the whole owner normally ends a registered driver too, which keeps this at MEDIUM.

### [MEDIUM] A teardown's stop is not classed as deliberate

**Location:** internal/shedverbs/loopwait.go:618

**Issue:** `deadLoopStop` recognises the teardown's mark and words the detail "the pair's session end stopped the loop", but keeps the cause `loop-exited`.
The envelope carries no `deliberate_stop`, and a status still reading running is written failed with `(loop-exited)`.
The comment of `DeliberateStopCause` names a teardown as an end of this kind.
The branch runs no interrupt hook, so no halt note is misclassed.

### [MEDIUM] No test joins the end sequence to the deliberate halt

**Location:** internal/shedverbs/loop_unix_integration_test.go:28

**Issue:** `TestEnd` checks that the notice exists, `TestLoop_TerminatingSignalIsMarkedInTheLoopLog` uses a scripted `EndedBy`,
and the deliberate row of `TestUntilStop_DeadLoopStopsLoopExited` writes the mark by hand.
Nothing checks that the notice an end writes is the one the loop reads, which is the link that fails in F1.
The unnamed sender is the defect this change fixes, so the test-economy rule admits a row for it.

### [LOW] The early-exit stop ignores a lym end's mark

**Location:** internal/shedverbs/loopwait.go:678

**Issue:** `loopExitedEarlyStop` passes `loopExitedCause` without asking `loopEndedByLym`, though it copies the same marks into the detail.
With F1 fixed, a loop ended before it wrote its pid file would name lym as the sender in the detail and still stop as `loop-exited`.

### [LOW] The run report counts a deliberate stop as a failure

**Location:** internal/reportengine/stops.go:158

**Issue:** `noteStop` sets `Failure` for every halt note, and the tally counts each non-empty one.
A deliberate stop adds a `<producer>: loop-ended-by-lym` failure, while an awaiting stop is already left out.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md:65

**Issue:** `ender.end` now writes a file under a lock for each record before it signals.
Every cancel, teardown, hand-over and reap that ends registered processes runs that code, so a fault there breaks more than `shedverbs`.

### [LOW] The notice text breaks up the account of the end sequence

**Location:** internal/runproc/doc.go:40

**Issue:** The doc reads "List prunes a notice with its record, and Remove removes it. It then sends SIGTERM to each recorded leader's group".
The subject of the second sentence was `End` and now reads as `Remove`.

### [NIT] A test fixture keeps the old signal mark

**Location:** internal/shedverbs/loopwait_test.go:656

**Issue:** `recordTerminatingSignals` always writes a sender clause, so the row feeds a mark that only an older binary wrote.

## Rejected

- `EndProcess` writes no notice, so a loop it ends would blame an outside sender (lens code-correctness, LOW): `lym tender reap` uses it only on orphans, whose pair is gone or whose working directory is deleted, so no later invocation reports that loop's halt.

## Answers to the focus list

- **Notice coverage:** a selected record gets its notice; a descendant does not (F1).
  `QuitRecord` writes none, but its one caller ends pushes, which have no loop below them.
- **Paths outside the end sequence:** the teardown's `killLoop` sends SIGKILL after the end sequence has run, and the mark it leaves is F3.
  An out-of-memory kill or a machine stop leaves no signal mark, and `unmarkedExitCause` words those as before.
- **Ordering and left-over files:** the notice is on disk before the first signal, and a listing prunes it only once its process is gone.
  Listings read `.json` files alone, so no reader takes a notice for a record.
- **Dead-loop paths:** the teardown and early-exit paths disagree with the decision (F3, F5).
  A busy stop leaves the pid file, and the retry reads the same log.
- **Outside sender:** the clause reaches `loop.detail` and loom's halt note.
  The status reason holds only `loop-exited`.
  The decision asks that the halt names the sender, which the detail and the note do, so this is no finding.
- **Consumers:** `sheddriver`, the driver stencil and the way-forward text need the flag (F2), and the run report needs the kind (F6).
- **Ratchet:** the `arm.go` entry fell from 1157 to 1122, its exact line count, and the moved function gained only `EndedBy`.
  No check is loosened.
- **Tests:** the changed tests check what their names say, and the missing link is F4.
