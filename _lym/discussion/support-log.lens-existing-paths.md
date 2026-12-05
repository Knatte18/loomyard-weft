```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the existing code paths that meet the record's new state (the dobby's triage memory, the board guard, events, config keys and the orch's sweep). For each one I say whether the record's decisions survive it.

**Findings**

- **MEDIUM — D1: an owed triage line can be lost while an agent is in flight.**
  - `postTriage` keeps `LineOwed`, set by an intake conclusion, and clears it at the end of any tick where no fresh-note post failed.
  - D1 stops a line at `full` from going while an agent is in flight. If the plan does that by skipping the post, the tick ends with `!freshFailed` and the owed flag is cleared even though no line went.
  - Under `batch` cadence with a long `triage_batch_min`, the owed line is then lost until the time or count trigger fires.
  - D1 should say that a line held back by an in-flight agent keeps `LineOwed`, the same as a failed post does.
  - Evidence: `internal/dobbyengine/triage.go`, the end of `postTriage`: `if memory.LineOwed && !freshFailed { … LineOwed = false }`.
- **MEDIUM — Constraints / D2: `PATTERN-engine-parity` is not named for the new `triage` role.**
  - A new launched role must get the same skills, guards and hooks on every engine, and a test compares each role's launch manifest across engines.
  - The piecer's landing had to add `internal/shuttleparity/producers_test.go`.
  - The record's constraints list `PATTERN-reed-panes` and `PATTERN-shuttle-provider-seam` but not engine parity, so the parity test may fail on, or silently skip, the new role.
  - Evidence: the piecer commit `1946d5254` stat lists `internal/shuttleparity/producers_test.go | 22 +`.
- **LOW — D1 / D6: the record doesn't say which dobby step concludes the agent, and `runTriage` stops during an adopt hold.**
  - `runTriage` returns at once while `d.adoptHolds` stands.
  - If the conclusion (deadline, report read, hand-on) sits in the triage step, an agent past its deadline is neither stopped nor handed on for the whole hold.
  - The piecer has its own `piecerStep` in the loop.
  - The record should put the conclusion in a step of its own, or say that it waits out the hold.
  - Evidence: `internal/dobbyengine/triage.go` `runTriage`: `if d.deps.Triage.Notes == nil || d.adoptHolds { return }`; `loop.go:863` calls `d.piecerStep` separately.
- **LOW — D7 override: clearing a `triage_skip` brings the note back late.**
  - The note stays in `Seen`, and possibly in `DueListed`, so it is never fresh again.
  - It is listed again only when another line goes, and is never re-marked due once it has been listed due.
  - The orch's own Releasing notes sweep still takes it once it is past `beam.triage_wait_h`, so nothing is lost, but the record's override text implies the note comes back at once.
  - Evidence: the `postTriage` fresh test `!slices.Contains(memory.Seen, …)`, and the due test `!slices.Contains(memory.DueListed, …)`.
- **LOW — D1: no `triage` hub event at the agent's start.**
  - Today a posted line records `hubevents.KindTriage`.
  - The record doesn't say whether starting the agent records that event or only the settle does, so the event record would show no line for a batch the agent took.
  - Evidence: `postTriage`: `d.recordEvent(hubevents.KindTriage, "", eventText(line))` after a successful post.

**Paths traced**

- D1:
  - `triageStep` and `advanceTriage` (Seen, Held, DueListed): survive.
  - `postTriage` `LineOwed` clear: breaks (finding above).
  - `triageLineGoes`: survives.
  - The re-post on hand-on is not re-fired by `Seen`, so it must be posted on its own path: survives as D6 states.
  - `hubTriageDeps.Post` requires a live orch, which matters only for the hand-on: survives, with retry.
  - The adopt-hold skip in `runTriage`: LOW above.
- D2:
  - `config.go` key categories (`CategoryNone` for the piecer's keys): survives if the new keys mirror them.
  - The shuttle parity test: MEDIUM above.
- D3:
  - `triageLine` reads `ActionDarnFromTriage`, which stays `orch`: survives.
  - `Decide` with an unread level answers at `off`, which is `none`: survives.
- D5:
  - The `commit` path in `board.go` runs `checkIntakeStrand` at line 185, then `checkRunLocks`, `checkProjectRules`, `checkDiscussedPromotion`, `checkTaskCreation` and `checkParkChanges`, so a triage guard placed beside the intake guard is judged on every write: survives.
  - `normalizeTask` clears `triage_skip` on a promoted note: survives.
  - `MoveInQueue` refuses non-orch sessions, and D4 needs no queue move: survives.
  - `UpsertTaskWithRecord` and `refuseRunAgent` refuse slugged agent names, and the agent needs neither: survives.
  - `replay.go` re-checks only run locks and field changes, not strand guards. The bound "refused, never doubled" holds under the local write lock, and the orch and the dobby share the owner machine: survives.
  - The guard must key on the `triage` role, not on a slug, because the prime dobby's strand may carry no slug. D5 says role: survives.
- D6:
  - `Important` and `callerOf` with `decidingCallers`: survive once `triage` is added; `ClassLymSettle` is important whatever the actor.
  - `[dobby report]` batching by `lym-settle` class: survives.
- D7:
  - The orch's Releasing notes sweep of covered notes past `beam.triage_wait_h`: survives; the race is bounded by D5.
  - The override by clearing a skip: LOW above.

**Further tool calls**

1. Read `queue.go`, `recordupsert.go`, `serveopen.go` and the strand checks in `board.go`/`projectrelease.go`: my context lacked the other board paths that judge `strandName`.
2. Read the `board.go` commit-path checks and the piecer's naming: my context lacked the order of the guards and how the piecer's strand and actor are named.
3. Read `hubevents/importance.go` and the dobby's settle-event readers: my context lacked how `decidingCallers` and `lym-settle` are read.
4. Read `replay.go`'s change and remove checks: my context lacked whether replay re-runs strand guards, which D5's bound relies on.
