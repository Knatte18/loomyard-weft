---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go:224
    summary: the restart cap resets on any reading that is not idle-and-untaken, so a held session reading with the line still untaken clears the count and lets a dropping provider be restarted without limit
    fix: "Make the seam tell taken apart from not idle. In internal/dobbyengine/triageagent.go change TriageAgentDeps.LineUndelivered to return a small result, for example a struct with Taken and Idle bools (or a tri-state), and in internal/beamcli/dobbyagents.go#LineUndelivered fill it from PromptTaken and SessionIdle's probe.Idle. In restartUndeliveredTriageAgent reset d.triageLineRestarts to 0 only when the line reads taken; when it reads untaken but not idle, clear only d.triageUndeliveredStrand so the grace starts again. Update the wire in internal/dobbyengine/triageagent_test.go to the new seam shape, and add one assertion to AnAgentWhoseLineNeverReachedItsIdleSessionIsRestartedTwice (or a row beside it) where a held, untaken reading between restarts leaves the cap in force."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triageagent.go:237
    summary: when endTriageAgent succeeds but the LineOwed write or triageagent.Remove fails, the record stays with its strand stopped, the next tick's reading of the stopped strand fails, and the restart is never retried, so the line waits for the deadline hand-on
    fix: "In restartUndeliveredTriageAgent, before calling LineUndelivered, finish a restart already begun: when agent.Ended is set and agent.StrandGUID equals a remembered restarting strand (a new daemon field set just before endTriageAgent and cleared once the record is removed), run the LineOwed update and triageagent.Remove again and return. Unverified: whether concludeTriageAgent's other branches already treat an Ended record specially; read them before choosing the key."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/startprompt.go:53
    summary: PromptTaken's doc says an events file that does not read fails, but only os.Stat is checked; a read error or a PromptOffset past the file's size reads as not taken with a nil error
    fix: "In Runner.PromptTaken replace the os.Stat check with an os.ReadFile of state.EventsPath that returns its error, and return an error when state.PromptOffset exceeds the file's length; then match the turn start on the data read (or have turnStartMatchedSince's caller pass the bytes). Keep promptTurnStartedSince's behaviour for its existing caller in run.go."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:936
    summary: the package doc's triage-agent section still says the agent is concluded only when its report reads or its deadline passes; the restart of an agent whose line never reached its idle session was added and then dropped to keep the file at the 1000-line cap
    fix: "Add to the triage-agent bullets of internal/dobbyengine/doc.go one or two lines saying that before the deadline an agent with no report whose idle session never started its line is ended and its record removed with its notes unmarked, so the line goes again, up to triageLineRestarts times. Free the lines by tightening other prose in the same file so it stays at or under 1000 lines (PATTERN-file-length)."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: the board entry's Idea scopes the check to a line started on an already-live triage strand, while the diff checks every standing agent, and the change description does not name or explain the widening
    fix: "In _lym/landing/summary.md, under the paragraph that introduces the check, add a sentence stating that the check covers every triage agent because each start opens a fresh strand (triageagent.Start through RunnerShuttle.StartNamed), so a condition on an already-live strand would never fire."
---

### [MEDIUM] Restart cap resets on a held reading, not only on a taken line

**Location:** `internal/dobbyengine/triageagent.go:224`
**Issue:** `runnerAgentShuttle.LineUndelivered` (`internal/beamcli/dobbyagents.go:43-55`) answers false both when the line is taken and when it is untaken but `SessionIdle` reads the session held: operator activity, a draft, a pane too short, or an unmatched turn start (`internal/shuttleengine/session.go`, the held branch of `SessionIdle`).
`restartUndeliveredTriageAgent` then sets `d.triageLineRestarts = 0`.
The doc at `triageagent.go:212` and the `triageLineRestarts` constant's comment both say the count runs "since a line was last read as taken".
One held reading during a restarted agent's grace clears the cap, which is what keeps a dropping provider from restarting agents in a loop.

### [LOW] A restart whose record write fails is not retried

**Location:** `internal/dobbyengine/triageagent.go:237`
**Issue:** `endTriageAgent` marks the record ended and stops the strand before the `LineOwed` update and `triageagent.Remove` run.
When either fails, the record stands for a stopped strand.
On the next tick `LineUndelivered` fails in `SessionIdle`'s live-strand check, so the function returns at the reading's error and never finishes the restart.
The line then waits for the deadline's hand-on to the orch, though the step is logged as one a later tick tries again.

### [LOW] PromptTaken reads an unreadable events file as not taken

**Location:** `internal/shuttleengine/startprompt.go:53`
**Issue:** The doc says "an events file that does not read" fails, but the code checks only `os.Stat`.
`turnStartMatchedSince` (`internal/shuttleengine/sendsignals.go`) returns false on a read error or on an offset past the file's size, so `PromptTaken` reports the line untaken with a nil error.
With an idle session, that restarts an agent that may have taken its line.

### [LOW] Package doc omits the restart path

**Location:** `internal/dobbyengine/doc.go:936`
**Issue:** Commit `eb61f11` added five lines on the restart to the triage-agent section, and `063ca64` removed them to keep the file at the 1000-line cap.
The section now says the dobby concludes the agent once its report reads or its deadline passes, while the diff adds a third way an agent ends before its deadline.

### [LOW] Change description does not explain the widened check

**Location:** `_lym/landing/summary.md`
**Issue:** The board entry's Idea checks a line started "on a triage strand that is already live".
The diff calls the check for every standing agent with no report before its deadline (`triageagent.go:190-193`).
The widening is sound, since `triageagent.Start` always launches a fresh strand (`internal/triageagent/shuttle.go`) and a literal condition would never fire, but the change description neither names nor explains it.

## Rejected

- A missing unit test of `Runner.PromptTaken` and of `runnerAgentShuttle.LineUndelivered`: under the test-economy rule a missing test for a single path is no finding unless it broke before or guards something critical, and the turn-start match it reuses is already the one `typePendingPrompt` relies on.
- Merge danger `two-way` with blast radius `dobby`: the diff changes no record format or config meaning, and the daemon fields are in memory only, so the call holds.

## Focus departures

- "internal/dobbyengine/triageagent.go and loop.go: does the new delivery check fire only when the triage line starts on an already-live strand": every triage start opens a fresh strand, so no start lands on an already-live strand; I judged the check against every standing agent instead, and recorded the gap as F5.
- "do the new tests cover ... the fresh-strand case?": no such case exists for the same reason. The delivered case with no restart is covered by every other `TestTriageAgent` subtest, whose wired `LineUndelivered` answers false.
