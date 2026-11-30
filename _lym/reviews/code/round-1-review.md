---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/loop_test.go#TestRun_PassExitWakesTheLoop
    summary: No test covers the exit-code arms of the Advanced trigger. Removing the refused-continue arm fails nothing, and nothing shows that a failed pass waits for the probe tick instead of respawning on its exit-woken tick.
    fix: "In internal/dobbyengine/loop_test.go, give TestRun_PassExitWakesTheLoop's table an exit-code field (an int) that each row's SpawnPass fake sends as PassExit{Code: tt.code}, and add two rows with the run at Producer \"Run-Shed\". Row one: the first pass exits PassExitContinueRefused (79) and later passes exit 0 without moving the run. stopAt 2, wantPasses 2, and assert that the second spawn is full: record the continue flag SpawnPass receives and want false. Row two: every pass exits 1 with Error \"boom\", without moving the run. stopAt 2, wantPasses 1. Existing rows keep code 0. Unverified: that each new row fails when its arm of the Advanced expression in triggerFor (internal/dobbyengine/passes.go:413) is removed or inverted; run each row against that mutation once."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/loop.go#awaitWake
    summary: The amended board entry reports a defect (Seen, Cause, Fix) and asks for its fix, but no commit of the review range carries the Root-Cause trailer the rubric requires.
    fix: "Add a commit to the branch (git commit --allow-empty is enough) whose message carries the trailer line `Root-Cause: dobby's loop had no wake on the exit of a pass it spawned; planPass ignores the pass's own status writes, so the next pass waited for the probe timer of notice_probe_s`."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/passes.go#collectExits
    summary: collectExits resets d.exitsRead on every call. When Runs, recordOwed or ReadState fails later in that drivePasses call, the exits read this tick never reach triggerFor, so a run a pass moved on waits for the probe tick again.
    fix: "In internal/dobbyengine/passes.go, stop resetting d.exitsRead at the top of collectExits. Instead create the map when it is nil and add each exit read to it. In drivePasses, clear d.exitsRead (set it to nil) right after the planning loop over runs finishes, so an exit read on a tick whose listing or state read failed is still planned on the next tick. Update the exitsRead field doc in internal/dobbyengine/loop.go:448 to say it holds the exits read and not yet planned."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/loop_test.go#TestRun_PassExitWakesTheLoop
    summary: No test covers a move seen by history length alone, the historyLen a resumed parked run's flight records, or the Advanced trigger a first pass's exit gives once its run is listed.
    fix: "In internal/dobbyengine/loop_test.go, add a row to TestRun_PassExitWakesTheLoop whose SpawnPass fake increments run.HistoryLen and leaves run.Producer unchanged. Want 3 passes over 3 ticks, as the moves row does. Pin the parked.go:147 snapshot with a test that lists a parked run whose ResumePass exit moves it on (its HistoryLen grows and it turns running) and wants a pass on the exit-woken tick. Build it on the parked-run harness in internal/dobbyengine/parked_test.go; unverified: that this harness can tick without a probe, so read it first."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/loop.go#awaitWake
    summary: No test drives awaitWake's branch for an exit channel closed without a value, which turns the close into the code-1 failure.
    fix: "In internal/dobbyengine/loop_test.go, add a row to TestRun_PassExitWakesTheLoop whose SpawnPass fake returns a channel it closes without sending. Want the second tick woken within the probe interval, no second pass, and the state record's run entry at FailingPassCount 1 with FailingPassError \"the pass ended without reporting an exit\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description quotes the idle gaps before the change (about 55 s of 1m38s, gaps of 10 to 23 s) as what it fixes, but gives no figure after the change, which the rubric's rule on improvement claims requires.
    fix: "In _lym/landing/summary.md, either add the start-to-Run-Shed time and the gaps between rows from a run driven by the current code, next to the 55 s figure, or say that the before figure is the board entry's observation and no after figure was measured, with the test as the evidence."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/loop.go#nextWait
    summary: The nextWait doc still speaks of an event only, though its caller now passes a wake that may be a pass exit, and a pass exit resets the wait to the probe interval too.
    fix: "In internal/dobbyengine/loop.go, reword nextWait's doc to say \"while no run is in flight and nothing woke the loop\" and \"On a wake, a watch event or a pass exit, or while a run is in flight it returns zero\", and rename the event parameter to woke in its signature and body."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/loop_test.go#TestRun_PassExitWakesTheLoop
    summary: No test checks that an exit wake waits out the one-second floor before its tick.
    fix: "In TestRun_PassExitWakesTheLoop, after h.run, assert that h.clock.waits contains a 1-second wait (wakeFloor) before each tick after the first. The harness's loop clock advances no time during a tick, so the full floor is waited."
---

The diff does what the amended board entry asks.
The loop's wait now wakes on the exit of a pass the dobby spawned.
The tick that reads the exit plans the next pass when the pass moved the run on.
The probe timer stays as the fallback.
`TestRun_PassExitWakesTheLoop` shows a pass exit giving the next pass with no probe tick.
A yield writes no history and leaves the producer unchanged (`internal/shedengine/run.go`, the `outcome == Yield` case).
So the moved-on test cannot drive a pass on every wake while a run waits at a row.
Failed, covered and owned-elsewhere exits keep waiting for the probe tick.
`awaitWake`'s case indexing, closed channels, the timer racing an exit, and flights already ended are all handled.
None of the findings blocks.

### [MEDIUM] No test covers the exit-code arms of Advanced

**Location:** `internal/dobbyengine/loop_test.go#TestRun_PassExitWakesTheLoop`
**Issue:** `triggerFor` (`passes.go:413`) sets Advanced for a refused continue pass and never for a failed one.
The refused-continue test in `passes_test.go` and the failing-pass tests tick only as probe ticks, and every `TestRun_PassExitWakesTheLoop` row exits 0.
So removing either guard fails nothing, including the one the change description names against respawning a failing pass every second.

### [MEDIUM] No Root-Cause trailer on the bug fix

**Location:** `internal/dobbyengine/loop.go#awaitWake`
**Issue:** The board entry has `## Seen`, `## Cause` and `## Fix` sections: it reports a defect and asks for its fix.
None of commits `cea3add51`, `a99194026` and `d20efbfb7` carries `Root-Cause:`.

### [LOW] Exits read on a failing tick lose their Advanced trigger

**Location:** `internal/dobbyengine/passes.go#collectExits`
**Issue:** `collectExits` deletes each flight and replaces `d.exitsRead` with a fresh map.
When `deps.Runs`, `recordOwed` or `ReadState` fails afterwards in `drivePasses`, the next tick's `collectExits` empties the map again.
The moved-on exit is lost, and the run falls back to the probe tick.

### [LOW] Untested snapshot paths: history length alone, parked resume, first pass

**Location:** `internal/dobbyengine/loop_test.go#TestRun_PassExitWakesTheLoop`
**Issue:** The moves row changes the producer and the history length together.
No test reads a resumed parked run's flight or a first pass's zero snapshot on an exit-woken tick.

### [LOW] awaitWake's closed-channel branch is untested

**Location:** `internal/dobbyengine/loop.go#awaitWake`
**Issue:** No test in the package closes an exit channel, so the `readExit(exit, ok)` call with `ok` false in `awaitWake` is never driven.

### [LOW] Change description gives a before figure with no after figure

**Location:** `_lym/landing/summary.md`
**Issue:** The description opens with the 55 s of idle gaps the change removes, but gives no time measured on the current code.

### [NIT] nextWait doc names only an event

**Location:** `internal/dobbyengine/loop.go#nextWait`
**Issue:** `sleep` now reports a pass-exit wake through the same result, which the caller passes as `event`.

### [NIT] Exit wake's one-second floor is not asserted

**Location:** `internal/dobbyengine/loop_test.go#TestRun_PassExitWakesTheLoop`
**Issue:** The test records the clock's waits but never reads them.

## Rejected

- Merge danger: the two-way door holds. The diff changes in-memory state only, with no record format, config meaning, data deletion or outward push, and the `dobby` blast radius covers it.
- Scope: every change traces to a goal point of the board entry or is forced by one (code-scope lens); there are no `Added after Discussion` entries.
- The pause-lift test change moves its assertion and tightens it, so it is no loosened check and needs no trailer.
- A hot loop from a Run-Shed run whose history grows on a yield: a yield writes no history entry, so this cannot happen.
