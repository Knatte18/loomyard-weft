# Hand an operator-only step an agent asks for to the orch and board

When a run's agent asked its parent for a step only the operator can take, such as `lym tenter approve`,
the run relay's answerer could answer it from the run's records, typically by telling the agent to wait for the step.
That answer closed the question, and the relay then batched the agent's held-turn notices for an hour,
so nothing reached the operator or the orch while the run sat idle at its writer row.

## What changes

- **The answerer hands such a question on.**
  `contracts/stencils/autonomy/autonomy-answerer.md` adds a hand-on case for a question that asks for a step needing the operator's terminal or hands,
  and forbids answering it, a "wait for it" answer included.
  The verdict gains an `operator_step` key: on such an escalate, the exact command the operator runs.
- **The relay files the step on the board.**
  `internal/relayengine/stepnote.go` takes an escalate verdict that names an `operator_step` and files one `user` note naming the command,
  through `lym board upsert` under the relay's name.
  The note's slug comes from the run's slug and the question's id, and `lym board get` is read first, so it is filed once.
  A note that fails to file stays owed in the relay record, and each tick retries it.
- **The relay closes the note once the run moves on.**
  The relay record keeps the row and history length the run's status stood at when the note was filed.
  Once the status stands elsewhere, or the run leaves the dobby, the tick closes the note done with `lym board set-status`.
  A run whose status did not read at filing closes its note only once it leaves the dobby.
  `RunStatus` gains `Row` and `HistoryLen`, read in `internal/beamcli/dobbyrelay.go` from the shed status.
- **Shared board calls.**
  `internal/relayengine/usernote.go` now holds the get, upsert and close calls that both the halt notes and the question notes use.
- **The orch role** says that lym files such a note for a question too and hands the question over,
  and that the orch answers it only once the operator has taken the step.

## Design decisions

- **The question stays open instead of being answered.**
  The handed-on question is an open creel question with the orch.
  The dobby's existing question stall then chases it after `beam.halt_chase_min` and posts its knock-off after the second chase,
  so a run held on an operator step reaches the chase and the knock-off as other stalls do.
  No new stall kind was added for this.
  A writer held with no agent turn and no open question is already covered by the idle stall, which this change leaves as it is.
- **"Shows done" is read as the run moving on.**
  No lym verb reports whether a given operator step, such as a tenter approval, has been taken.
  So the relay counts the step as taken once the run's status leaves the row and history length it asked at, or the run leaves the dobby.
  The note's body also names the command that closes it sooner.
- **The command comes from the answerer.**
  The relay does not parse the question for a command: the answerer names it in `operator_step`, with backticks stripped.
  An escalate without the key files no note, so the existing hand-on cases behave as before.

## To check by hand

- The answerer prompt change takes effect only on a live answerer.
  Ask a run agent to request `lym tenter approve`, and check that the question reaches the orch, that one `user` note names the command,
  and that the note closes once the run passes its row.

## Merge danger

**Door:** two-way
**Blast radius:** relayengine
