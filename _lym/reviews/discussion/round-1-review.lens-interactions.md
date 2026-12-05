```yaml
lens: interactions
outcome: reported
```

Task: interactions lens, round 1 of the discussion review of full-triage-agent. I checked every pair of decisions that act on the same state or mechanism, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D4 × D5, one-write create and release against the release bound: **broken** (F1).
- D4 × D5, `depends_on`, body and labels set in the create write: held.
- D4 × D5, a project kept or carried from a removed note: held. `Store.MergeTasks` carries the first removed project only when the upsert names none.
- D1 × D6, in flight against conclusion, `LineOwed` kept, first tick after conclusion: held. `piecerStep` runs before the deferred `runTriage` in `tick`.
- D1 × D6, notes marked seen only at a settle or a posted hand-on, and the hand-on re-rendered over the notes `covered()` still selects: held. `advanceTriage` drops gone notes from the seen set.
- D1 × D6, an owed hand-on counted as in flight, retried every tick without limit: held. While the orch is down, a `full` line would fail to post today too, and its notes stay fresh.
- D1 × D6, restart, with the agent kept in the state record and the conclusion in its own step outside the adopt hold: held.
- D1 × D5, the triage record written at the start, after `Start` returns: held. The intake writes its record in the same order (`intakeagent/agent.go:112-118`).
- D5 × D6, strand stopped and record removed at the conclusion, and a strand the record does not name refused: held.
- D2 × D1, model and deadline read at each start: held.
- D3 × D1 and D4, start, darn and skip rows read `lym` only at `full`, and the prompt lists only the verbs open at the line's level: held.
- D3 × the existing `darn-from-triage` row kept `orch` at `full`: held. `covered()` still widens the types and leaves out skipped notes, and the hand-on line's ask still reads that row.
- D4 × D7, a skip the orch clears: held. The note stays in the seen set, so `postTriage` lists it, though not as new, on the next line that goes.
- D6 × hubevents, actor `triage`: held. A `lym-settle` is important by class, and board writes are important through `callerOf`.
- D4 × D7 release rule: held. The bundled-fixes project and the orch's own beam are left to the orch, per the Auto-mode assumption.
- Acceptance criteria × D1, D2, D6 (dobbyengine broad test): held.
- Acceptance criterion × D4 and D5 (boardengine guard test, first pass row): **broken** (F1).
- Acceptance criteria × D3 (stopclass) and D6 (hubevents): held.
- Constraints × D5 (`checkDiscussedPromotion` still applies) and × D1 (`PATTERN-autonomy-table`, `PATTERN-file-length`): held.

**Findings**

F1. BLOCKING, design. Location: `_lym/discussion/decision-record.md` D4 (one-write create and release), D5 (release bound) and the D5 acceptance criterion.
- Summary: D4 makes and releases a task in one write, but the board drafts a task made from a note even when that write sets a null status. D5 then refuses any later release of a task the write did not create, so the triage agent can never release a task. The acceptance row "a merge that edits the kept listed note into a released darn task … pass[es]" asks for an outcome the board does not produce.
- Evidence:
  - `internal/boardengine/draft.go:33-46`: `applyDraftRule` drafts every task with an empty status that was not a task when loaded. It skips only slugs in `released`, which `board.go:161-168` fills only for a raddle promote.
  - `internal/boardengine/draft_test.go:61-68` pins that "a note upserted to a task with a null status reads draft".
  - The merge release row at `draft_test.go:111-119` seeds a task that already exists.
  - `store.go:1315-1319` applies `set_status` before `applyDraftRule` runs at `board.go:177`.
- Fix: settle how the triage strand's tasks get released. One option is a release write that D5 allows for a draft darn task this strand created earlier, with the created slugs tracked in the triage record. Another is a board change that excludes a triage-made task from `applyDraftRule` in its creating write. A third is to leave the release to the orch. Then align D4, D5 and the boardengine acceptance row with that choice.

Tool call:
1. Searched `internal/intakeagent/agent.go` for the order of the record write and the start, to judge D1 × D5. My context had the intake guard and its board listing, but not when the intake writes its record.

No throwaway repositories were created.
