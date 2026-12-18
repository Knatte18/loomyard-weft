```yaml
lens: code-correctness
outcome: reported
```

**Per function / branch — case run — verdict**

- `settleAnswerer` escalate with `operator_step` ("`lym tenter approve`"): `takeUpStep` then `startHandOn` — correct; if `startHandOn`'s `putAnswerer` fails, next tick re-reads the verdict and `takeUpStep` finds the step already recorded — correct (idempotent).
- `settleAnswerer` escalate without `operator_step`: `takeUpStep` returns early; old behaviour — correct.
- `takeUpStep` empty step / nil `Verb`: returns — correct.
- `takeUpStep` `readRecord` fails while the following `startHandOn` `putAnswerer` succeeds: step dropped for good — later ticks go straight to `handOnQuestion` (HandOn set), verdict never re-read, note never filed; only a log — defect (F2).
- `takeUpStep` first `putStep` fails: returns, nothing filed; `startHandOn`'s write under the same lock most likely fails too, so the verdict is re-read next tick — correct in practice.
- `takeUpStep` second `putStep` fails after the note was filed: record keeps `NoteOwed: true`; next tick's `payStep` reads "already stands" and clears it — correct, though the hub event says "filed no user note … already stands" about the relay's own note (NIT, F4).
- `payStep` `RunState` errors: `Placed` stays false; note files and then closes only on the run leaving the listing — matches the doc.
- `payStep` `RunState` ok, upsert fails: `Placed` set, `NoteOwed` stays, failure recorded once per episode — correct.
- `fileStepNote` note already stands: returns nil — correct.
- `fileStepNote` step with inner backticks ("`lym tenter approve` in X"): `strings.Trim` strips only the leading backtick → body "`lym tenter approve` in X`" — broken code span (NIT, F5).
- `settleSteps` nil `Verb` / empty Steps: nil — correct.
- `settleSteps` `Runs` nil or not known: `gone` never true — correct.
- `settleSteps` gone && owed: removed without a note — correct.
- `settleSteps` owed: retried — correct.
- `settleSteps` filed, run halted at the same row: a Halt Stuck or driver failure at Darn-Write runs `appendHistory`, HistoryLen 4→5, `runMovedOn` true → note closed "done" while the operator step is still untaken (`foldsInto` folds only a repeated budget-exempt Stuck, so the first halt always appends; a `goto` back to the same row also appends) — defect (F1).
- `settleSteps` filed, note already removed by hand: `closeUserNote` returns nil since the note does not stand; relay still records "closed the user note" and removes the step — the event misreports a close that never ran (LOW, F3).
- `settleSteps` close fails: error joined, `continue` keeps the step, retried — correct.
- `runMovedOn` unplaced / nil RunState / read error / not found → false; same place → false — correct.
- `putStep`/`removeStep`: nil map initialised; delete safe — correct.
- `userNoteStands`/`upsertUserNote`/`closeUserNote` on Verb error and on `!OK`: each wraps with the note slug — correct (`upsertUserNote`'s `!OK` returns bare `errors.New(put.Error)`, existing behaviour carried over). Board guard (`taskguard.go:79`, `userstep.go:28`) admits the relay's `set-status` on a `user` note — correct.
- `fileUserNote` refactor: behaviour identical — correct.
- `pairRunState`: `Row = CurrentProducer`, `HistoryLen = len(History)`; not-found returns zero values with found false — correct.

**Findings**

1. F1 — MEDIUM — design — `internal/relayengine/stepnote.go:381` (`runMovedOn`, used by `settleSteps` at :359): any history growth at the same row counts as "moved on", so a Halt Stuck, a driver failure (callErr) or a `goto` at the row the agent asked at closes the user note as done while the operator step is untaken. Evidence: `shedengine/run.go` appends history on the callErr and Halt Stuck branches (`appendHistory("")` before `persistFailed`/`persistHalt`), `foldsInto` (`run.go:811`) folds only a repeated budget-exempt Stuck; `goto.go:168` appends a goto entry.
2. F2 — LOW — design — `internal/relayengine/stepnote.go:270-276` (`takeUpStep`): a failed `readRecord` (or first `putStep`) drops the step with only a log, and the caller proceeds to `startHandOn` (`answerer.go:342-344`); once HandOn is stored, later ticks take the `entry.HandOn != ""` branch (`answerer.go:333`) and never re-read the verdict, so the step's note is never filed — contradicting the doc comment's "a note that fails stays owed".
3. F3 — LOW — design — `internal/relayengine/stepnote.go:360-365` with `usernote.go:518-521`: `closeUserNote` returns nil when the note no longer stands, and `settleSteps` then records the hub event "closed the user note %s" although no close ran.
4. F4 — NIT — design — `internal/relayengine/stepnote.go:281` with `:313-315`: a note filed by the first `payStep` whose record write then fails is re-filed on retry as "filed no user note … already stands", a misleading event for the relay's own note.
5. F5 — NIT — design — `internal/relayengine/stepnote.go:265`/`:318`: `strings.Trim(step, "`")` only strips edge backticks; a step holding an inner code span ("`lym tenter approve` in X") yields a broken code span in the note body.

Tool calls:
1. Read `noteStep` (relayer.go) and `foldsInto` (shedengine/run.go) — manifest lacked `noteStep`'s episode semantics and the fold rule deciding whether a same-row halt grows the history length.
2. Read `isUserStep`/`isDone` (boardengine) — manifest lacked whether the relay guard admits the relay's set-status close of a user note.

No throwaway repository created.
