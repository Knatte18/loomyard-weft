# Hand a run agent's operator-only step on and file a note for it

A run agent's question can ask for a step only the operator can take, such as `lym tenter approve`.
The answerer took such a question and told the asker to wait for the step.
Nothing reached the operator, so the run stayed held until the operator noticed.

## What changes

- The answerer's contract lists such a question among those it hands on, and forbids answering it, even with "wait".
- The answerer's verdict gains an optional `operator_step` key on `escalate`: the exact command the operator runs.
- When an escalated verdict carries `operator_step`, the relay files one user note naming that command, then hands the question on as before.
  The note's slug is built from the run's slug and the question's id, and the relay reads the entry first, so it is filed once.
  A note that fails to file stays owed, and each tick retries it.
- The relay records each such step with the row and row exits the run's status stood at when the note was filed.
  A row exit is a status history entry whose outcome is done, reroute or skipped, so a halt at the same row leaves the note open.
- Each tick closes the note with status `done` once the run stands at another row or counts more row exits, or leaves the dobby.
  A close that fails is retried at the next tick.
- `dobbyengine.OperatorStepNote` takes a generic key, a halt's or a question's, so both note kinds share one slug builder.
- The user-note code in `internal/relayengine/usernote.go` is split into shared read, file and close calls.
- The orch role contract says a question handed on this way already has its note, that the orch answers once the step is taken,
  and that it never answers with "wait", since the open question keeps the run chased.
- `pattern/PATTERN-run-relay.md` and the `relayengine` package doc describe the new path.

## Not covered

A run held at a writer's row with no agent turn is still not chased or knocked off by this change.

## To check by hand

- `runMovedOn` in `internal/relayengine/stepnote.go` decides when the note closes by comparing row and row exits with the values at filing.
  History entries of the same row may count as a row exit and close the note while the step is untaken, or fail to count when the run did move on.
- The tests cover the file-then-close cycle against a fake board.
  No real operator step was run through a live answerer.

## Merge danger

**Door:** one-way
**Blast radius:** relay
