```yaml
lens: code-correctness
outcome: reported
```

Correctness lens: I ran each function and branch the diff adds or changes against a concrete case.

**Per function or branch**

- `postTriage`:
  - A line at full with no agent: the agent starts, a triage event is recorded and nothing is posted. Correct.
  - A line at full while an agent is in flight: it is skipped, an owed `LineOwed` is kept and the notes stay fresh. Correct.
  - A line holding only due notes while an agent is in flight: the due notes are not recorded, so a later probe tick retries. Correct.
  - A failed start (load-config, resolve, engine, record or state error): the line falls through to `Post`. Correct.
  - A line at halts or off: `triageAgentTakes` is false and the line posts unchanged. Correct.
  - The conclusion runs earlier in the same tick and the state is read again, so a new agent can start right after one concludes. Correct.
- `triageAgentTakes`:
  - A nil `Shuttle` or `Resolve` returns false.
  - At full the decision goes through `lymActs`, which asks `stopclass`. Correct.
- `startTriageAgent`:
  - No write open at the level returns an error. Correct.
  - `StartNamed` fails: `StartTriageRecord` writes nothing and `StrandGUID` stays empty, so nothing is stopped. Correct.
  - `StartNamed` succeeds but the record write fails: the GUID is set and `endTriageAgent` stops the strand. Correct.
  - The record stands but `UpdateState` fails: the strand is stopped and the record removed. Correct.
  - An attempt directory from the same second is removed first; only one agent runs at a time, so it can only hold a concluded agent's report. Correct.
- `StartTriageRecord`:
  - `start` returns an error: `UpdateJSON` writes nothing. Correct.
  - An existing `triage.json` that does not decode: `readJSONUnlocked` fails before `start` runs, so every later start fails (`internal/state/state.go:168`). See finding 2.
- `RemoveTriageRecord`:
  - No record: `os.Remove` gives `ErrNotExist`, which counts as no error. Correct.
  - Lock directory missing: `ErrNotExist`, which counts as no error. Correct.
- `concludeTriageAgent`:
  - A nil `Shuttle` or `Notes` returns at once. Correct.
  - A state read error is logged once per episode. Correct.
  - No agent returns. Correct.
  - `HandOn` set: the hand-on is posted again. Correct.
  - Settled report: the agent is ended, then settled. Correct.
  - Escalate: the agent is ended and the hand-on owed. Correct.
  - Unreadable report before the deadline: it waits. Correct.
  - Unreadable report after the deadline: the hand-on is owed with the parse error. Correct.
  - No report after the deadline: the hand-on is owed. Correct.
  - A failed write after `endTriageAgent`: the next tick reads the report again and repeats the step. The second `StopStrand` only logs a warning, so this is idempotent. Correct.
- `readTriageAgentReport`:
  - A missing file reads as not written. Correct.
  - A list in place of the `notes` map is a YAML error, so the agent waits for the deadline. Correct.
  - Escalate with no question, or a report with no why, is refused. Correct.
  - A slug outside the listing is refused. Correct.
  - A bare `task` outcome is refused because the prefix `task ` does not match. Correct.
  - Empty `notes`: the report passes and every listed note counts as waiting. Correct.
- `triageSettleText`:
  - Two notes in one task are grouped in first-seen order. Correct.
  - A note with no outcome counts as waiting. Correct.
- `settleTriageAgent`:
  - The `UpdateState` failure returns, and the next tick re-reads the report and re-settles. Correct.
  - Batched with a successful append: no post. Correct.
  - Batched append fails: the line is posted as a wake. Correct.
  - Post fails: the event is recorded as batched. This matches the piecer. Correct.
  - Nil `RecordEvents`: the line is posted and nothing recorded. Correct.
  - The level comes from `agent.Level` with read true. Correct.
- `oweTriageHandOn`:
  - The update writes `HandOn` only when the GUID matches. Correct.
  - A failed update means the next tick re-reads the report. Correct.
- `postTriageHandOn`:
  - A `Notes` error is logged. Correct.
  - A failed post leaves `HandOn` owed and the notes unseen. Correct.
  - A successful post followed by a failed `UpdateState`: see finding 1.
- `triageHandOnLine`:
  - A skipped note is not covered, so it is left out. Correct.
  - Every note made a task or removed gives an empty list body and still ends with made, removed and reason. Acceptable.
- `triageAgentBoardWrites`:
  - A nil `Tasks` gives none and none.
  - `DobbyTasks` reads every board entry, notes included (`internal/battencli/dobbyreads.go:693,713`), so an unchanged note is not counted as removed. Correct.
- `markTriageListed`: new notes enter seen and leave held, and due notes enter due-listed. No duplicates. Correct.
- `endTriageAgent`: a `StopStrand` error is logged and the record is still removed. Correct.
- `deliversBatched` and `deliversBatchedAt`:
  - A nil `Report.Level` gives a nil `readLevel`, which answers the unread column as before. Correct.
  - A read error answers the unread column. Correct.
- `runTriage`: the conclusion runs before the adopt-hold check. Correct.
- beamcli `StartNamed` and `Start`: the delegation keeps the gate and the background wait. Correct.
- `hubTriageDeps` wires `Agent` for every dobby. Correct.
- `LoadConfig`: a `triage_agent_timeout_min` of 0 is refused, and the floor is 1. Correct.

**Findings**

1. **LOW, design.** `internal/dobbyengine/triageagent.go:464-476` (`postTriageHandOn`)
   - A hand-on that posts but whose `UpdateState` then fails leaves `HandOn` set.
   - The next tick posts the same `[dobby triage]` hand-on to the orch again, and records a second triage event.
   - Evidence: `triageagent.go:464` posts, `:468-475` returns on the failed update without clearing anything, and `:303-305` re-posts whenever `HandOn` is set.

2. **LOW, design.** `internal/boardengine/triageguard.go:36-38` (`StartTriageRecord`)
   - A `triage.json` that does not decode fails every start, because `UpdateJSON` reads the old record before calling `start`.
   - Only a conclusion removes the record, and none happens without an agent. So the dobby falls back to posting every full line to the orch, logged once per episode, until someone removes the file by hand.
   - Evidence: `internal/state/state.go:168-171`, and `RemoveTriageRecord` is called only from `endTriageAgent` (`triageagent.go:550`).

No throwaway repositories were created.

Tool calls:
1. Grepped `idleCeiling`, the `Deps.Tasks` wiring and `TaskView`: I needed to know whether a slow conclusion could be delayed and how the board reading is wired.
2. Read `battencli.DobbyTasks`: I needed to confirm it returns notes, so an unchanged note is not counted as removed in the hand-on.
3. Read `state.UpdateJSON` and `lock.AcquireWriteLock`: I needed how `StartTriageRecord` and `RemoveTriageRecord` behave with a missing or corrupt record.
