---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/runwatch_test.go#TestRunWatch
    summary: no row pins that a pause over a done child, with batten still running, owes its line, though the runfsm.Paused arm of watchStop now alone carries that case
    fix: "In TestRunWatch, add a row named APausedLandingPostsItsLine whose act is: w.writeChild(\"done\", \"Finalize\"); w.tick(landingView); w.tick(landingView, func(r *RunView) { r.Run = runfsm.Paused }). It leaves batten's state at running, as a pause intent does, and its want is []string{\"[run watch] task: paused; batten running at Land; child done at Finalize\"}."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/runwatch_test.go#TestRunWatch
    summary: AHaltedLandingPostsItsLine sets batten blocked, so it passes without the Halted arm and duplicates BattenBlockedAtLandOverADoneChildPostsItsLine, over a halted-with-done-child input runfsm.Derive never yields
    fix: "Delete the AHaltedLandingPostsItsLine row from TestRunWatch. In _lym/landing/summary.md under ## Tests, replace its bullet with one for the APausedLandingPostsItsLine row F1 adds, saying it pauses a run at Land over a done child and expects its line."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:365
    summary: After landing still says a landing that succeeds sends nothing, while the run watch passage the diff edits says each landing sends a landed line
    fix: "In contracts/orchrole/orch-role.md under ## After landing, replace \"and a landing that succeeds sends nothing, bar one records-stop line when the prime's records side did not pull.\" with \"and a landing that succeeds sends one `[run watch]` line at `landed` under `beam.run_watch: stops`, bar one records-stop line when the prime's records side did not pull.\""
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:36
    summary: the blast radius names dobbyengine only, while the diff also changes the orch role contract, which tells every orch session how to treat a landed line
    fix: "In _lym/landing/summary.md, change the line **Blast radius:** dobbyengine to **Blast radius:** orch."
---

### [MEDIUM] A pause over a done child has no covering row

**Location:** `internal/dobbyengine/runwatch_test.go#TestRunWatch`
**Issue:** Before the diff a done child was a stop by itself, so a pause after the child finished was told whatever `watchStop`'s derived-state switch held.
Now the `runfsm.Paused` arm alone makes that reading a stop when a pause intent leaves batten's state at running (`internal/runfsm/state.go:83-86`).
The only paused row, `AChildGoingFromBlockedToFailedAndAPauseLiftingOverItEachPost`, sets batten paused over a failed child, so the batten-state and child-state arms already make it a stop.
Dropping `runfsm.Paused` from `internal/dobbyengine/runwatch.go:290` leaves every row passing, though the board entry asks that a pause still sends its line.

### [LOW] AHaltedLandingPostsItsLine tests no halt

**Location:** `internal/dobbyengine/runwatch_test.go#TestRunWatch`
**Issue:** The row sets `r.State` to `blocked` with the halt, so the batten-state arm owes the line with or without the `runfsm.Halted` arm.
What it pins, batten blocked over a done child, is what `BattenBlockedAtLandOverADoneChildPostsItsLine` pins.
Its input cannot occur: `runfsm.Derive` reads `Halted` only from a child that is blocked, failed or awaiting (`internal/runfsm/state.go:87-97`), and the halt over a blocked or failed child is covered by existing rows.

### [LOW] After landing contradicts the run watch passage

**Location:** `contracts/orchrole/orch-role.md:365`
**Issue:** The diff's new line at `contracts/orchrole/orch-role.md:103` says a `landed` line reports a landing.
At `beam.run_watch: stops`, the default, `watchRun` owes that line for every landing unless `beam.land_notice` is on (`internal/dobbyengine/runwatch.go:214-222`).
After landing, in the same document, still tells the orch a landing that succeeds sends nothing.
The board entry wants the orch to hear of each landing through that line.

### [LOW] Blast radius leaves out the orch role contract

**Location:** `_lym/landing/summary.md:36`
**Issue:** The diff changes `contracts/orchrole/orch-role.md`, which every orch session reads to decide whether a `[run watch]` line opens an investigation.
A wrong rule there changes how each orch handles landings, which reaches past `dobbyengine`.
The `two-way` door holds: the diff changes no record format, setting meaning or outward push, and reverting both files restores the old behaviour.

## Rejected

- No finding on `watchStop`'s correctness: a done child always derives `landing` or stronger (`internal/pairteardown/runread.go:241-242`), a failed Land or Worktree-Teardown row leaves batten's state off running, and `landed` needs batten done, so Worktree-Teardown cannot be failed or running at `landed`.
- No finding on the dedup at `internal/dobbyengine/runwatch.go:208`: a stop over a done child differs from the preceding running reading in batten's state or episode, and `Last` persists across a restart.
- No loosened-check finding: the changed expectations in `StopsTellsOnlyTheStops` and the renamed cancelling row still compare exactly and now pin the behaviour the board entry asks for.
- No scope finding: every hunk traces to a goal point or is forced by one, and the `unattended` point holds since the watch never reads `beam.autonomy`.
