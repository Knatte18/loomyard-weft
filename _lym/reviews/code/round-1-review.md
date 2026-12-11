---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/orchengine/watcher.go#recordSessionID
    summary: State.ExitRelaunch outlives the session it marks, because recordSessionID swaps in a new session id for the same strand (handoff cycle, refresh, distill) and keeps the mark, so a later resume runs without the note and every later fresh restart re-adds it, against the ExitRelaunch field comment and the restartExitRelaunched comment
    fix: "In internal/orchengine/watcher.go recordSessionID, when st.SessionID is non-empty and the reading names a different session id, set st.ExitRelaunch = false together with st.SessionID = reading.SessionID, before the save; leave the mark when st.SessionID was empty, since that is a first fill of the launch's own session. Then make the State.ExitRelaunch comment in internal/orchengine/state.go state that a new session on the same strand clears it, alongside the launch and bind that clear it. Add a row or assertion to the watcher test that drives recordSessionID's session-id change, seeding ExitRelaunch true and asserting it is false after the tick. Unverified: that a resume through restartExitRelaunched or relaunchAfterExit keeps the resumed session id in the provider's reading; relaunchStrand saves started.SessionID, which the start_test fake returns as the resumed id, but I read no engine's resume to confirm it, and if an engine gives a resumed session a new id the clear must also skip the first reading after a launch."
    origin: lens:code-correctness
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/orchcli/watch.go:320
    summary: The relaunch closure's dispatch on State.ExitRelaunch, the one branch that routes a refused resume's fresh restart through the exit note, is reachable only inside watchCmd's RunE, so no test fails if it is broken; the new row calls restartExitRelaunched directly from an unmarked seed under a test named for the exit relaunch's resume
    fix: "Move the closure's body in internal/orchcli/watch.go into a method on orchCLI, for example restartWatchedOrch(st orchengine.State, fresh bool) (orchengine.State, error), which restarts with launchNote{} for an unmarked st and otherwise reads c.beamSlug() and calls c.restartExitRelaunched; have relaunch(fresh) return a closure calling it. In internal/orchcli/start_test.go, change the row AFreshRestartOfTheRelaunchedSessionCarriesTheNoteToo to seed ExitRelaunch true and call the new method with fresh true, and add a row seeding ExitRelaunch false that asserts the fresh launch prompt lacks the exit note and the saved state is unmarked; let each row carry its seed's ExitRelaunch and the wanted mark instead of asserting the mark unconditionally. Rename the test to name the exit relaunch and its restarts, such as TestExitRelaunch_RestartsCarryTheExitNote. Unverified: that the beamSlug fake in newStartHarness resolves to payments; read fabricengine.PrimeName's use in the harness first, else assert the prime's note."
    origin: handler
  - id: F3
    severity: LOW
    class: design
    location: internal/orchcli/watch.go#restartExitRelaunched
    summary: A marked restart now fails, and ends the watcher, when beamSlug or RenderExitRelaunchNote fails, even for a resume that does not use the note, where before the change the same restart had neither dependency
    fix: "In internal/orchcli/watch.go, let restartExitRelaunched take the slug read's error too, or move the beamSlug call into it; when the slug read or RenderExitRelaunchNote fails, log a logger.Warn naming the cause and restart through c.restartForWatcher(asked, fresh, launchNote{exitRelaunch: true}) with no text, so the restart proceeds and keeps the mark; drop the early return of the error from the relaunch closure in watchCmd. Keep relaunchAfterExit as it is."
    origin: lens:code-correctness
---

### [MEDIUM] The exit-relaunch mark outlives the session it marks

**Location:** `internal/orchengine/watcher.go#recordSessionID`

**Issue:** `recordSessionID` (watcher.go:450–455) replaces `st.SessionID` when the strand's reading names a new session, as after a handoff cycle, refresh or distill, and leaves `ExitRelaunch` true.
That session started from the handoff pointer and never got the exit note.
Three things then go wrong.
First, the field comment at state.go:99 says the mark is true when "the session Strand runs was launched with the exit note" and that "Every other launch or bind clears it", and neither holds.
Second, `restartExitRelaunched`'s comment says a resume carries no note "since the resumed conversation already holds it", which is false for that conversation, so a usage-limit or tenting resume brings it back without the note.
Third, every later fresh restart of that strand re-adds the exit note, cycle after cycle, until a `lym beam start` or an adopt clears it, which goes past the goal's restart of "the session it replaces came from an exit relaunch".
The code-correctness, code-affected-set and code-scope lenses each raised this, the scope lens through the handoff-cycle part of its finding.

### [MEDIUM] No test reaches the closure's dispatch on the mark

**Location:** `internal/orchcli/watch.go:320`

**Issue:** The fix for the goal is the branch at watch.go:322 that sends a marked session's `Fresh` restart through `restartExitRelaunched`.
It lives in a closure inside `watchCmd`'s `RunE`, and no test runs it: replacing it with `c.restartForWatcher(st, fresh, launchNote{})` leaves every test green, which is the exact gap the goal describes.
The new row `AFreshRestartOfTheRelaunchedSessionCarriesTheNoteToo` calls `restartExitRelaunched` directly from a seed without `ExitRelaunch`, so it pins the method and not the dispatch, and it sits under `TestRelaunchAfterExit_ResumesTheSessionWithTheExitNote`, whose name describes the exit relaunch's resume.
The row does assert the note in the fresh prompt: its last spec's prompt must contain `` `lym beam stop payments` ``.
The resume through `restartExitRelaunched` and `adoptStrand`'s clear have no test either; they guard nothing critical, so they are no finding of their own.

### [LOW] A note the restart does not use can end the watcher

**Location:** `internal/orchcli/watch.go#restartExitRelaunched`

**Issue:** For a marked session the closure reads `beamSlug` and `restartExitRelaunched` renders the note before any restart, and a failure of either returns before `restartForWatcher`.
`restartOnTurnEnd` and `restartOnTentingChange` end the watcher on any restart error.
A resume of a marked session never joins the note (`onResume` is unset), yet it now fails on those reads, and a fresh restart that could have launched without the note ends the watcher instead.
The summary's claim that this matches the exit relaunch holds for `relaunchAfterExit`, whose resume does carry the note, but not for the resume here.

## Rejected

- Code-scope's finding that the `Resume` branch keeping the mark is unrequested scope: a usage-limit or tenting resume continues the same conversation, which still came from the exit relaunch, and a refusal of that resume at its first turn end is the restart the goal names. Keeping the mark through it is what the goal's durable knowledge needs. The part of the finding about a session a handoff cycle started is real and is kept as F1.
- `renewOrchAccount` clearing the mark while the watcher's resume keeps it: that path runs from an operator's `lym beam start`, a launch the goal does not cover, and the State comment's rule that every other launch clears the mark describes it correctly.
- A missing `Root-Cause:` trailer: the goal extends the exit note to a restart an arbiter ruling left out of the earlier run, an accepted gap rather than a defect in code, so it does not ask to fix a bug.
- The `two-way` door against the new `exit_relaunch` key: the key is additive, older binaries decode it as false under the tolerant-records rule, and a revert leaves an ignored key, so the call holds. The blast radius `orch` covers what the diff can break.
