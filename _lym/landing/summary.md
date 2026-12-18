# Restart a triage agent whose line never reached its session

The triage agent's start returns once its deferred prompt line has been sent, and nothing waits on the run after that.
Only a waited run types a dropped prompt line again.
So when the provider drops a line that the send read as submitted, the agent sits idle until its deadline.
The dobby counts it as running the whole time, and the line it was given goes nowhere.

The dobby now checks for this on each tick, while the agent has written no report and is before its deadline.
A line is undelivered when no turn of it has started and the session reads idle, or holds a draft in its input box.
Once every reading has said so for two minutes (`triageLineGrace`), the dobby restarts the agent.
It marks the triage record ended, stops the strand and removes the record, without marking the notes the agent took.
For a triage line it also sets the owed flag, so the line is handed on again and a new agent takes it.
A sweep line needs no flag: the notes its agent took are recorded as swept only when an agent concludes,
so a later sweep takes them again.
If a write fails after the strand has stopped, the next tick finishes the restart.

- `shuttleengine.Runner.PromptTaken` reads from a run's record and events file whether its deferred prompt line has started a turn.
  A run with no deferred line reads as taken, and so does a run on an engine that parses no session signals.
- `beamcli` connects the new `TriageAgentDeps.LineUndelivered` seam to `PromptTaken` and `SessionIdle`.
- `dobbyengine` does the restart in `restartUndeliveredTriageAgent`, which `concludeTriageAgent` calls.
- `docs/overview.md` and the package docs describe the restart.

## Design decisions

- The agent is restarted rather than sent the line again.
  A fresh session does not depend on the state of the pane that dropped the line,
  and the restart reuses the existing conclude and start paths.
- Any draft counts, because the probe says only that the box holds one, not what it says.
  An operator who leaves text unsent for two minutes in the pane of an agent that has not started its line gets it restarted.
- Restarts are capped at two (`triageLineRestarts`), counted since a line was last read as taken.
  Past the cap the agent stays until its deadline, which hands the line on to the orch, and the dobby logs this once per strand.
- The grace period and the restart count are kept in the dobby's memory only, so a dobby restart starts both again.
  No record format changes.
- A failed reading is logged once per episode and changes nothing.

## To check by hand

- The restart condition, at `restartUndeliveredTriageAgent` and its call in `concludeTriageAgent`
  (`internal/dobbyengine/triageagent.go`):
  it covers every triage agent before its deadline, not only one whose line was started on an already-live strand.
  Each start opens a fresh strand through `StartNamed`, so that narrower condition would never be met.
- The guards against restarting a working agent, in `internal/dobbyengine/triageagent_test.go`
  and `internal/shuttleengine/startprompt_test.go`:
  confirm that the tests pin that a taken line is never restarted, that a taken reading resets the cap,
  and that `PromptTaken` matches only the prompt line's own turn.
- The dropped line was seen on a live session.
  The dobby's tests feed it made-up readings, and `PromptTaken`'s tests use a fake engine's events file.
  Neither `PromptTaken` nor the draft reading was run against a real session.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
