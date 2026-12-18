# Restart a triage agent whose line never reached its idle session

The triage agent's start returns as soon as its deferred prompt line has been sent.
After that the start process exits, and nothing waits on the run.
Only a waited run types a dropped prompt line again, in its held-turn-end and lost-prompt checks.
So when the provider drops a line that the send read as submitted, the agent sits idle with an empty attempt directory until its deadline.
The dobby counts it as running the whole time, and every line it would take is held behind it.

The dobby now checks this on each tick.
While the agent has written no report and is before its deadline, the dobby asks whether its session reads idle with the prompt line never having started a turn.
Once every reading has said so for two minutes (`triageLineGrace`), the dobby restarts the agent.
It ends the agent the usual way, marking the triage record ended before it stops the strand, and then removes the record with the line's notes left unmarked.
For a triage line it also sets the owed flag, so the same tick hands the line on again and a new agent starts over the notes that are still fresh.
A sweep line needs no flag, because its notes were never recorded as swept.

- `shuttleengine.Runner.PromptTaken` reads from a run's record and events file whether its deferred prompt line has started a turn.
  It uses the same turn-start match that `Run.DeliverPendingPrompt` uses.
  A run with no deferred line reads as taken.
  So does a run on an engine that parses no session signals, because nothing would show the line's turn.
- `beamcli` connects the new `TriageAgentDeps.LineUndelivered` seam to `PromptTaken` and `SessionIdle`.
  The line counts as undelivered only when the prompt has not started a turn and the session reads idle.
- `dobbyengine` does the restart in `restartUndeliveredTriageAgent`, which `concludeTriageAgent` calls before the deadline when no report exists.

## Design decisions

- The fix restarts the agent instead of typing the line again into the same session.
  A fresh session does not depend on the state of the pane that dropped the line.
  The restart also reuses the existing conclude and start paths instead of adding a send path into a strand nothing owns.
- The grace period and the count of restarts are kept in the daemon's memory only.
  A dobby restart starts the grace period again, and no record format changes.
- Restarts are capped at two (`triageLineRestarts`), counted since a line was last read as taken.
  Past the cap the agent stays until its deadline, which hands the line on to the orch as before.
  This stops a provider that keeps dropping lines from causing a loop of restarts.
- A failed reading is logged once per episode and changes nothing.
  This includes a strand that has died, since the session probe then fails.

## To check by hand

The dropped line was seen on a live session and cannot be reproduced on demand.
The new test in `TestTriageAgent` feeds the dobby a reading that says the line was undelivered.
Nothing here ran `PromptTaken` against a real session's events file.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
