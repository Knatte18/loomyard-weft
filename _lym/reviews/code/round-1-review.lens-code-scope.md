```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points of the decision record for commit 6aab384d8.

**The decisions.** The record has a `## Goal` and empty other sections. It has no `Added after Discussion` entries and no `## Rulings` entries.
- **G1:** after an exit relaunch, the watcher's fresh restart following a resume refused at the first turn end carries the exit note.
- **G2:** the watcher knows durably, through a new `orchengine.State` field, that the session it replaces came from an exit relaunch. A closure variable does not survive a re-exec.
- **G3:** `ResetForFreshLaunch` decides whether that field is kept or cleared.

**Per change, the decision it traces to.**
- **C1:** `State.ExitRelaunch` field and its comment (`internal/orchengine/state.go:99-104`). Traces to G2.
- **C2:** `ResetForFreshLaunch` keeps `ExitRelaunch` and its doc comment says so (`state.go:502-503`). Traces to G3. The `state_test.go:292,318` assertion is forced by C2.
- **C3:** `launchNote.exitRelaunch` (`launchnote.go:13-14`), `relaunchStrand` saving `note.exitRelaunch` (`start.go:882`), and `relaunchAfterExit` setting the flag (`watch.go:203`). Traces to G2, as the field's writer. The `start_test.go:877,886` seed and clear assertion is forced by C3.
- **C4:** `adoptStrand` clears the mark (`start.go:1027,1038`). Forced by C2: since the reset keeps the field, a bind of another run's strand has to clear it.
- **C5:** `restartExitRelaunched` and the `relaunch(true)` (Fresh) branch of the closure's dispatch on `st.ExitRelaunch` (`watch.go:206-218, 319-330`). Traces to G1. The new row `AFreshRestartOfTheRelaunchedSessionCarriesTheNoteToo` (`start_test.go:928-934`) is forced by C5.
- **C6:** the same dispatch on the `relaunch(false)` (Resume) branch. The usage-limit resume (`restart.go:61-63`) and the tenting resume (`restart.go:135`) of a marked session now render the note and keep the mark on the new session. Traces to no goal point and is not forced by C5. It shows up in the summary's design decisions, which are the writer's own claim and not the measuring stick. See F1.
- **C7:** doc comments in `doc.go:274-276` and `restart.go:37`. Forced by C1 and C5. The `restart.go:37` sentence also describes C6's behavior.

**Per decision, the changes that build it.**
- G1: C5.
- G2: C1 and C3.
- G3: C2, with C4 forced by it.
- Every decision is built.

**Findings**

- **F1.** Severity MEDIUM, class `scope`.
  - Location: `internal/orchcli/watch.go:319-330`, the `relaunch(false)` branch.
  - Summary: the mark goes further than the one restart G1 asks for.
    - The watcher's Resume restarts keep it: the usage-limit resume and the tenting-switch resume.
    - The watcher's handoff-cycle reset keeps it too, because `ResetForFreshLaunch` keeps the field. This is C2 combined with the reset at `watcher.go:852`.
    - So a fresh restart rejoins the exit note even for a session that was never launched with it. For example, the session a handoff cycle started, or one that a usage-limit resume later followed with a refused resume. The goal asks only for the fresh restart that replaces a session coming from an exit relaunch.
  - Evidence:
    - The goal text in `_lym/discussion/decision-record.md`, ``the session it replaces came from an exit relaunch``.
    - `watch.go:322-329` dispatches on the mark for `relaunch(false)` as well as `relaunch(true)`.
    - `restart.go:61-63` and `restart.go:135` show that Resume runs for a usage limit and for the tenting switch.
    - `watcher.go:852` resets onto the same strand, and `state.go:502` keeps `ExitRelaunch` through that reset.
    - The summary's "Design decisions" section names this widening without any record entry licensing it.
  - Fix: limit the note and the kept mark to the restarts G1 names. The Resume branch restarts as before, with `launchNote{}`. The mark is cleared on any launch or reset other than the exit relaunch and its fresh restart, including the watcher's handoff-cycle reset. Alternatively, defer to the parent for an `Added after Discussion` entry that licenses the wider carry.

Tool calls: none. Throwaway repositories created: none.
