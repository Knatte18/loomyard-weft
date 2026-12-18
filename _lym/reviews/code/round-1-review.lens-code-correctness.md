```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each added or changed function and branch on concrete inputs.

**Per function and branch, the case I ran:**

- `runnerAgentShuttle.LineUndelivered` (`internal/beamcli/dobbyagents.go:43`):
  - runner build fails: returns `(false, err)`. Correct.
  - `PromptTaken` fails: `(false, err)`. Correct.
  - Prompt taken: `(false, nil)`. Correct.
  - `SessionIdle` fails, for example after the strand is stopped (`requireLiveStrand`): `(false, err)`. Correct.
  - Not taken and the session reads held (operator activity, pane too short, a turn start with no turn end, a draft): `(false, nil)`. That is the same answer as "taken". It matters in the `!undelivered` branch below (finding 1).
  - The runner is built through `primeShuttleRunner`, the same `primeAccess` the triage start's `TriageShuttle` uses, so `FindRun` resolves the agent's run. Correct.
- `Runner.PromptTaken` (`internal/shuttleengine/startprompt.go:35`):
  - `toldErr` set: fails. Correct.
  - guid with no run record: the `FindRun` error is returned. Correct.
  - `PromptLine == ""` (a relaunch clears it, `relaunch.go:88`): reads taken. Correct.
  - Engine that parses no session signals: reads taken. Correct.
  - Events file missing: the Stat error is returned. Correct.
  - Events file that stats but fails `os.ReadFile`, or a `PromptOffset` past the file's size: `turnStartMatchedSince` returns false, so it reads "not taken" with a nil error. Not correct (finding 3).
  - `PromptOffset == 0`: scans from 0. The skill-load instructions never equal the prompt line, so this is correct.
- `concludeTriageAgent`, before-deadline branch with `!written` (`internal/dobbyengine/triageagent.go:190-193`):
  - Report written but unreadable: no restart, concluded at the deadline. Correct.
  - Record with `HandOn` set: returns earlier, never reaches the restart. Correct.
- `restartUndeliveredTriageAgent` (`internal/dobbyengine/triageagent.go:214`):
  - `LineUndelivered` is nil: returns. Correct.
  - Reading fails: logged once per episode, the grace start is kept. Correct.
  - Readings for a new guid: the first sets `since`. Restart happens when `now-since &gt;= 2m` (minutes 2, 3, 4 in the test). Correct.
  - Cap reached and a new guid: logs once and stands. Correct.
  - Reading says not undelivered because the session is held while the line is still untaken: the restart count resets to 0. Not correct (finding 1).
  - `endTriageAgent` fails: returns, and the next tick retries. Correct.
  - `endTriageAgent` succeeds, then `UpdateState` or `triageagent.Remove` fails: the strand is already stopped, so the retry never runs. Not correct (finding 2).
  - Triage line: `LineOwed` is set, the same tick's triage step sees no record and the notes still fresh, and starts a new agent. Correct.
  - Sweep line: notes never marked swept, so the same tick's `sweepStep` lists them again. Correct.

**Findings**

1. **MEDIUM, design.** `internal/dobbyengine/triageagent.go:224-226`, with `internal/beamcli/dobbyagents.go:43-55`.
   - The restart cap resets on any reading that is not "idle and untaken", not only on a line read as taken.
   - `LineUndelivered` answers false both for "taken" and for "not taken, session not idle". The second covers a pane held by operator activity, one too short to read, a draft in the box, or a turn start with no turn end (`session.go` `SessionIdle` held branch).
   - On that false the dobby sets `d.triageLineRestarts = 0`. So one held reading during a restarted agent's grace clears the count, and a provider that keeps dropping lines can be restarted without limit.
   - This contradicts the doc at `triageagent.go:212` and the constant's comment, both of which say "since a line was last read as taken".
   - Fix: have the seam report taken and idle separately, or return a tri-state. Reset the count only on taken; on a non-idle reading, reset only the grace (`triageUndeliveredStrand`).

2. **LOW, design.** `internal/dobbyengine/triageagent.go:237-250`.
   - When `endTriageAgent` succeeds but the `LineOwed` write or `triageagent.Remove` fails, the record stays with `Ended` set while its strand is already stopped.
   - On the next tick, the reading of the stopped strand fails in `SessionIdle`'s `requireLiveStrand`, so the restart is never retried. The agent then stands until its deadline, which hands the line on to the orch.
   - The logged step and the general "the next tick tries again" contract say otherwise.
   - Fix: on a later tick, retry the owed-and-remove part for a record the dobby already ended for a restart (for example, keyed on the remembered strand or on `agent.Ended`) before reading the session.

3. **LOW, design.** `internal/shuttleengine/startprompt.go:53-56`.
   - The doc says an events file that does not read fails. But only a failing `os.Stat` fails.
   - A read error after a good Stat, or a `PromptOffset` past the file's size, makes `turnStartMatchedSince` return false (`sendsignals.go`). `PromptTaken` then reports "not taken" with a nil error.
   - Combined with an idle session, that can restart an agent that took its line.
   - Fix: read the file in `PromptTaken`, or have the matcher return its read error, and fail on a read error or an offset past the size.

Tool calls:
1. grep of `primeShuttleRunner` and `primeAccess` in `internal/battencli`: my context had `ShuttleRunner`'s wrapper but not its builder, and I needed to confirm the dobby's runner resolves the triage agent's run directory the same way the triage start does.

I created no throwaway repository.
