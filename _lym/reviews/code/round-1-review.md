---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shedverbs/loop.go:311
    summary: The hard stop lives only in the error text and a cleared transient class, which neither driver acts on, so an interrupted stop under the reinvoke policy is still re-stepped onto a status file that reads running.
    fix: "When WriteFailedStop returns an error, give the printed envelope no kind, the stop both drivers already refuse to re-launch. In runLoop (internal/shedverbs/loop.go), after the stop's step fields are final (after the interruptedRecord call at loop.go:329 for an interrupted stop), set the step map's kind to the empty string, for example `res.full[\"kind\"] = \"\"` behind a flag set in the err branch at loop.go:311, so shortStepErrFields at loop.go:370 copies an empty kind into the envelope; keep `transient` cleared as now. In loopExitStop (internal/shedverbs/loopwait.go), when err is non-nil set the `step` map's kind to the empty string before output.ErrFields at loopwait.go:741. Leave the steps-directory interrupted record's kind as it is. Facts this rests on: internal/sheddriver/driverules.go:291 hands back `!stop.OK && stop.Kind == \"\"` before every re-step rule, and contracts/stencils/shed/shed-template-driver.md says a stop with no kind always escalates and is never re-launched. Extend the two new subtests (loop_test.go `a failed write of the stop makes it a hard stop naming the write error`, loopwait_test.go `a failed write of a dead loop's stop makes it a hard stop naming the write error`) to assert env[\"kind\"] == \"\"; unverified: that each fails with the kind assignment removed. Update the doc.go lines 43-44 and 112, the runLoop and loopExitStop comments and the commit-message claim to name the empty kind as what makes the stop hard."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedverbs/loop.go:711
    summary: "The unrecorded-stop error's trailing way forward is the embedded stop's own, which says to re-run lym shed step --until-stop, contradicting the new clause that sends the stop to the parent before any re-run."
    fix: "In unrecordedStopError, move the `way forward:` clause to the end of the message so it is the trailing clause contracts/specs/refusal-spec.md defines, for example `shedverbs: could not record the failed stop of run %s, so status file %s does not record it: %v; unrecorded stop: %s; way forward: report the stop to the run's parent with the status file and the loop log %s before any re-run of lym shed step %s --until-stop`. Update the comment at loop.go:706-709 and the wantPrefix/wantSuffix in both new subtests (loop_test.go and loopwait_test.go) to the new order."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shedverbs/loopwait.go:695
    summary: loopExitStop puts the unrecorded-stop text in the envelope's error but not in loop.detail, while runLoop's detail carries it through stopDetail, so the two paths disagree on what loop.detail says about the unwritten status file.
    fix: "In loopExitStop, when WriteFailedStop returns an error, prepend the unrecorded-stop text to obj.Detail, as `obj.Detail = \"error: \" + errText + \"\\n\" + detail` after obj is built at loopwait.go:692-700, matching the `error: ` line stopDetail writes for runLoop (loopenvelope.go:139-141). Leave the AfterInterrupt cause at loopwait.go:730 on the original detail."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedverbs/doc.go:43
    summary: The doc and comments say the error opens with the write's error, but it opens with "shedverbs - could not record the failed stop of run ..., so status file ... does not record it" and only then the write's error.
    fix: "Reword each claim to what the text does, for example `its error names the write's error, the status file and the loop log`, at internal/shedverbs/doc.go:43, loop.go:208, loop.go:708 (`The error opens with writeErr` becomes `The error names writeErr`), loopwait.go:666, and _lym/landing/summary.md:12."
---

### [BLOCKING] The hard stop is not one that either driver acts on

**Location:** `internal/shedverbs/loop.go:311`, and `internal/shedverbs/loopwait.go:687` for the dead loop.

**Issue:** The Goal asks for the write's error in the envelope as a hard stop.
The diff changes only the envelope's `error` text and clears `transient`.
Neither driver decides by error text.
- `decideDrive` reads `kind`, `transient` and `loop.interrupt_policy` (`internal/sheddriver/driverules.go:283-345`).
- The prompt driver's stencil says to read `transient` and never match error text (`contracts/stencils/shed/shed-template-driver.md`).

An interrupted stop still carries `kind: interrupted` and its row's `loop.interrupt_policy`, which `runLoop` (loop.go:345-347) and `loopExitStop` (loopwait.go:702-704) fill from the status file.
Every loom row but Weave maps to `reinvoke` (`internal/loomshed/interruptpolicy.go`).
The Go driver therefore takes the rule "an interrupted step under the reinvoke policy: re-step" (driverules.go:337), up to `driveRepairCap`.
An error stop of kind `producer` goes to the tackler (driverules.go:341), and the prompt driver sends both kinds to a fork that may re-launch.

On every `WriteFailedStop` error other than a decode failure, the status file stays readable and reads `running`.
Those errors are a failed `MkdirAll`, a failed lock acquire and a failed `UpdateJSON`.
A re-step then starts a fresh loop that steps the row again: the Goal's failure, unchanged.
The commit message's claim that "neither the loop nor its driver re-steps it by class" holds only for the class.
Both drivers re-step by kind and policy.

The repository already has a stop both drivers refuse to re-launch: an error with no kind.
That covers driverules.go:291 and the stencil's no-kind bullet.

### [MEDIUM] The trailing way forward contradicts the new one

**Location:** `internal/shedverbs/loop.go:711`

**Issue:** The message ends with `unrecorded stop: <stopText>`.
For an interrupted stop, that text carries its own `; way forward: … then re-run lym shed step <run> --until-stop`, as `loopwait_test.go`'s new wantSuffix shows.
`contracts/specs/refusal-spec.md` puts a message's way forward in its trailing clause.
A reader that takes the trailing clause re-runs, which is the opposite of the new clause's "before any re-run".

### [LOW] The dead-loop stop's detail omits the unrecorded write

**Location:** `internal/shedverbs/loopwait.go:695`

**Issue:** `runLoop` builds `loop.detail` through `stopDetail(errText, …)`, so its detail opens with the unrecorded-stop error.
`loopExitStop` keeps `detail` as the dead-loop evidence alone.
A reader of `loop.detail` sees that the status file went unwritten on one path and not on the other.

### [LOW] "Opens with the write's error" is not what the text does

**Location:** `internal/shedverbs/doc.go:43`

**Issue:** `unrecordedStopError` opens with `shedverbs: could not record the failed stop of run %s, so status file %s does not record it:` and puts the write's error after that.
The package doc, the `runLoop`, `loopExitStop` and `unrecordedStopError` comments and the change description each say the error opens with the write's error.

## Rejected

- Affected-set F4, `ReportLoopArmError` still logs a failed `WriteFailedStop` (loopenvelope.go:235): the Goal names only the loop's stop and the dead-loop path, so the arming refusal is outside this task's scope. The scope lens reached the same verdict.
- Correctness 2, the child's step record at `envelope_path` keeps its transient class: that record is what the child returned, and with F1's empty kind the Go driver hands the stop back at driverules.go:291, before any rule that reads the record.
- `unrecordedStopError` with an empty `Loop.LogPath` or `StatusPath`: a running loop always has both, since `runLoop` locks and logs under them before it steps.
- A missing status file's wording ("status file … does not record it"): accurate for an absent file, and the write's own error, "does not exist; Shed never seeds one", follows it.
- Test economy: the two new subtests reach different functions (`runLoop` and `loopExitStop`), each through a `{` status file that makes the strict read fail. The transient assertion fails without the clearing, because `LeavesToDriver` claims `board-claim`, so the loop does not re-step it and the class would reach the envelope. No existing test asserts the old warn-only behaviour.
- Merge danger `two-way`, blast radius `shed`: the diff changes no record format, config meaning or outward push. The envelope keys stay as they were.
