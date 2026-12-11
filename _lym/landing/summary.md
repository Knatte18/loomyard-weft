# Drop review escalation forwards whose round is settled before the orch

A review escalation sometimes reached the orch after its round had already been settled.
The orch's `lym loom circling accept` was then refused with "not awaiting",
or a run-watch line named a halt the run had already left.
The orch must not get such a forward at all,
and an accept that still arrives late must not read as a failure.

## What changes

- **The autonomy module reads the run's state again before it forwards** (`internal/autonomyengine/settled.go`).
  `Deps.RunState` reads the state of the run's own shed run from its status file.
  Just before `dispatch` mails the orch, the module judges two kinds of item:
  - a run post or run notice whose halt stamp names a review or budget escalation is dropped once the run no longer awaits;
  - a run-watch line telling a halted run is dropped once the run is no longer blocked, failed or awaiting.

  A run with no status counts as having left the stop.
  A drop mails nothing and records a hub event.
  The dobby wiring reads the state from the pair's status file (`pairRunState` in `internal/beamcli/dobbyautonomy.go`).
  `dobbyengine.RunWatchHalt` reads the derived run state from a run-watch line, next to the code that renders the line.
- **`circling accept` answers a late call on an accepted round as settled** (`internal/loomcli/circling.go`).
  Two cases reach this path: the run is no longer awaiting, or it awaits at a row that is not a Bouncer.
  The accept then finds the newest Bouncer row in the run's history whose latest round is escalated.
  When that round's decision is accept, the verb answers ok with `settled: true`, the row, the round and a note that nothing more is needed.
  It records nothing and gives no resume hint.
  A round settled by continue, a `continue` call and a read that fails all get the same refusal as before.

## Design decisions

- Questions are never dropped, even when stamped, because the asker is still waiting for an answer.
- If the state cannot be read, the item is forwarded unjudged.
  A failed read never hides a halt from the orch.
- The check sits in `dispatch`, so it covers both routes an escalation takes: the module's mailbox and the dobby's handed lines.
  At autonomy `off` the module does not route, so the forward is unchanged there.
  The settled answer from `circling accept` covers a late call at that level too.
- The escalation check compares the run's state only, not the row.
  A run that resumed and then awaits at a later Bouncer counts as still awaiting, and its old forward still goes out.

## Tests

- `TestModule_DropsAForwardWhoseRunLeftItsStop` hands the module escalations and halt lines over a real creel store.
  It covers runs that still stand at the stop, runs that resumed and a run with no status, and one row goes through the mailbox.
  It expects a forward only where the run still stands at the stop, and a drop event where it does not.
- `TestCirclingVerb_AnswersALateAcceptOnASettledRound` covers an accept on a run running past an accepted round,
  and on one awaiting at a later row that is not a Bouncer.
  It expects the settled ok with no record.
  Two new rows in `TestCirclingVerb_Refusals` keep the refusal for a round settled by continue and for a late `continue`.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
