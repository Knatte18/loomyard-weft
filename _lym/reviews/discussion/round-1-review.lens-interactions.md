```yaml
lens: interactions
outcome: reported
```

Interactions lens: pairs of decisions over shared state, run against each other, then the acceptance criteria checked against them. 4 findings (3 MEDIUM, 1 LOW).

**Pairs checked**
- D1 × D2, level names declared once in `stopclass` and the alias reader beside them: held.
- D1 × D3, the three levels as the table's columns: held.
- D1 × D3 × D10, the `halts` wording "operator still makes and releases tasks from notes" against the Sketch-promotion row: broken (F4).
- D2 × D6, the walk over `run_settings` that now also hold the four triage keys: held.
- D2 × D9, lines stamped with the new names while old stamps read through the alias reader: held.
- D3 × D4, the `arbiterstop` budget site asking the "accept past spent budget" row: broken (F3).
- D3 × D4, unread level (`full` for accept rows, `off` otherwise) against today's readers (`loomcli` reads full, `runAutonomy` and `arbiterstop` read off): held.
- D3 × D6, the per-worktree config row (`orch` at `halts` and `full`) against the operator or hub orch setting loomyard's triage_types in the prime's beam.yaml: held.
- D3 × D7, the intake row (`lym` at `full` only) against the intake staying with the prime's dobby: held.
- D3 × D9, the darn-from-triaged-notes verdict deciding release or proposal: held.
- D5 × D9, the role file dropping per-level statements while the triage how-to moves to `role-triage.md`: held.
- D6 × D8, a covered note read over its chain while the held set keys on "covered at the last tick": broken (F2).
- D6 × D8, `triage_wait_h` due listing against D8's closed trigger list: broken (F1).
- D7 × D8, a beam dobby's empty memory and an old-format state record both holding every covered note: held at `full` (the sweep takes them). At `halts` and `off` held notes are never surfaced, which is the operator's anyway: held.
- D7 × D8, the intake-conclusion trigger staying with the prime's dobby: held.
- D8 × D9, one line per level when any fresh note triggers the tick: held. A `halts` line may re-list old notes for proposal when only a `full` note was fresh; that is noise, not a contradiction.
- Acceptance criteria D4, D8 and D9 against D3's cells: the D4 criterion's "budget accept is allowed at `halts` alone" carries F3; the others held.
- Constraints PATTERN-config-layers, daemon-wakeups and tolerant-records against D6 to D8: held.

**F1 — MEDIUM, design. `decision-record.md` D8 ("When a line goes").** A note that comes due sends no line.
- D8's trigger list is closed ("A line goes on a dobby tick when one of these holds") and has no due trigger. Yet D8 says "the due listing at triage_wait_h keeps today's rule".
- Today a probe tick with a due note posts on its own: `internal/dobbyengine/triage.go:198-199`, `if !owed && (!d.probeDue || len(due) == 0) { return }`.
- Under D8, a note already listed new is never listed due unless some other fresh note triggers a line. The full-level release of a lone due note stalls, and below `full` it is never proposed again.
- `role-autonomy.md:184-185` relies on "the dobby lists every bug note it does not hold as due by then".
- Fix: add "a listed note has waited triage_wait_h on a probe tick and no line listed it due" as a trigger, and add a row for it to the D8 acceptance test.

**F2 — MEDIUM, design. D8 held set, third bullet, with D6 and D7's per-note chain reads.** A note whose chain fails to read on one tick is held for good.
- Each tick records only "the set of notes that were covered at it". A note whose cadence or types did not read is not covered at that tick.
- On the next tick it reads covered, was created before the last tick started, and was not covered then, so it is held forever. Nothing is ever listed for it.
- Today `recordedBugNotes` carries a note whose level did not read when the previous tick held it: `internal/dobbyengine/triage.go:63-74` (`note.LevelUnread && slices.Contains(last.BugNotes, …)`).
- D8 replaces "bug notes" with "covered notes" and says nothing of the unread case.
- Fix: D8 keeps the carry, recording a note whose chain did not read as covered when the previous tick recorded it.

**F3 — MEDIUM, consistency. D3 row "accept a review round past its spent budget", D4, and the D4 acceptance criterion.** The arbiter is not the orch.
- The level branch for this row sits in `arbiterstop.RuleBudget`. That is lym's arbiter ruling, not an orch action: `internal/arbiterstop/budget.go:47`, `case level != dobbyengine.AutonomyOn`.
- D3 gives the row `orch` at `halts` and `operator` at `off` and `full`. D4 has each site ask "its action's verdict", and the criterion says "the budget accept is allowed at `halts` alone".
- So the arbiter site must read `orch` as "the arbiter may accept", against D3's own meaning of `orch` ("the orch alone") and `lym` ("lym alone").
- The circling verb, which the orch or the operator runs, reads the same row. There `operator` at `off` must allow an accept on the operator's word.
- One row cannot serve both sites. D4's "a site whose action the table lacks gets a row" leaves open whether the arbiter's accept is a separate action.
- Fix: D3 gives the arbiter's budget accept its own row with the `lym` verdict at `halts`, or states that the arbiter acts under the `orch` verdict.

**F4 — LOW, consistency. D1 and the D10 `halts` glossary line, against D3's row "promote a motif run's Sketch to its raddle run" (`orch` at `halts`).**
- D1 and D10 say at `halts` "the operator still makes and releases tasks from notes".
- A Sketch is a board note (`NoteView.Sketch`, `internal/dobbyengine/triage.go:37`), and promoting it makes a task from a note, which D3 gives the orch at `halts`.
- The support log's fix for this, interactions 7 ("from notes" added), did not remove the clash.
- Fix: the D1 and D10 wording excepts a Sketch's promotion.

Tool calls:
1. Read `loomengine.ApplyAutonomy` and its callers, plus `docs/overview.md` around the perch autonomy line, to check D3's Discussion and raddle `setting`/`lym` cells and their unread level against today's code.
2. Read `loomcli.runAutonomy`, to see what an unread level reads as at the Discussion and raddle site.

No throwaway repositories were created.
