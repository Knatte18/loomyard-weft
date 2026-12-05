```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points and the `Added after Discussion` entries.

**Per change → the Goal point it builds**
- C1: `stopclass/actions.go` adds the four rows and `KeyOrchWakeBatched`/`KeyReportBatchMin`, and extends the `set-triage-keys` row text. `stopclass_test.go` adds rows. → Takes: the four D2 rows and the keys under the `set-triage-keys` row. `KeyReportBatchMin` is forced by the row text.
- C2: `orchengine/autonomytable.go` maps the keys, and `docs/overview.md` updates the autonomy block. → Takes: rendered into the orch's autonomy text and the overview's block. The role file is filled from `AutonomyTable()` at runtime (`orchengine/prompt.go:108`).
- C3: `beamsetting.go` key constants; `dobbyengine/config.go` Config fields, spec, refusals and the batchable-class check (run by `configreg` `CheckLoad`); `template.yaml`; `config_test.go`. → Takes: the keys in beamsetting, with their defaults, minimum and refusal.
- C4: `hubevents/event.go` adds the `Class`/`Beam`/`Delivery` fields, the class and delivery constants, `BatchableClasses`, `KindRunNotice` and `KindReportFlush`. `record.go` changes Draft and write. Also `doc.go` and the tests. → Takes: the optional hub event fields; Exports: the class constants and delivery values.
- C5: `Recorder.Append`, `boardengine.RecordEvents` and the `EventRecorder` signature return an error; `beamcli/dobbyevents.go` returns it. → D1 ("the dobby's event seam returns the append's error").
- C6: `reportflush.go`, `lymdirs.ReportMarkName`, `hubgeom` `ReportMarkPath`, `Geometry.ReportMarkPath`, the `loop.go` tick call and `started`, `ReportDeps`, and `reportflush_test.go`. → Takes: the report flush with its mark under `.lym`, named by lymdirs.
- C7: `events.go` `recordRunEvent` and the halt hand-back; `severe.go` chase; `runnotice.go` batch/wake; `landnotice.go` `Class`/`Sketch`, `landNoticeClass` and batch-then-clear. → Takes: class tags on every dobby event of the five classes; landnotice's owed line cleared after the append; the piecer entry (a halted landing is a hand-back).
- C8: `beamcli/dobbydeps.go` moves `runNoticePost` and `readLevelOrError` into `dobbyevents.go`, and the ratchet drops to 1565. → Forced: C6's `Report` wiring reuses `readLevelOrError`, and PATTERN-file-length lets the ratcheted `dobbydeps.go` only shrink.
- C9: `triagesetting.go` renames `parseTriageTypes` to `splitCommaList`. → Forced by C3/C6 reusing it.
- C10: `dobbyengine/doc.go`, `hubevents/doc.go` and the `docs/overview.md` prose. → D1's review criterion (docs describe the flush and its keys).
- C11: the flush records a `report-flush` event (`reportflush.go:114`). → Forced by the existing convention that the dobby records an event at each act's site (`dobbyengine/doc.go` hub-events list). Not unrequested.

**Per Goal point → changes**
- The four D2 rows, rendered: C1, C2.
- The keys under the `set-triage-keys` row: C1, C3.
- The optional fields `class`, `beam`, `delivery`: C4.
- The report flush and its mark: C6. Its scope-by-board-parent rule is effectively unbuilt in production (F1).
- Class tags on every dobby event of the five classes, hand-back halt and run notices included: C7.
- Landnotice's owed line cleared after the append: C5, C7.
- Piecer entry, a halted landing is a hand-back: C7 (`landNoticeClass`).
- Delivers, "Every run event the dobby sends carries a class and a delivery": partly built (F2).
- Exports: C1, C4.
- The other `Added after Discussion` entries are outside this part's Takes line, and no change builds any of them; none is a finding:
  - the arbiter frame
  - D5/D6 stand
  - F10 triage out of scope
  - the note-skip flag
  - the D3 actor naming
  - D4 piecer, then D4 arbiter and the D9 seating
  - the knock-off rename
  - D5 and D7 approved
  - D6 tackler → arbiter → orch
  - the D8 digest entries

**Findings**

F1 — MEDIUM, scope — `internal/dobbyengine/reportflush.go:153-162`, `reportScoped`
D1 asks that the flush scope events by the run's parent beam, looked up on the board by the event's slug. Production `Tasks` (`battencli.DobbyTasks`) sets `TaskView.Parent` only for released, not-yet-started tasks (`internal/battencli/dobbyreads.go:717-723`; `starts.go:45` "read for released tasks"). So every started or landed run reads `Parent == ""`, and the board-parent rule never applies: scope always falls back to the event's `beam`. The test passes only because its fixture sets `Parent` on running tasks (`reportflush_test.go:87-89`). The summary claims board-parent scoping. Fix: read each run's parent for scoping, such as the hubgeom `ParentOf` path or `boardengine.ParentBeam`, not `TaskView.Parent`. Alternatively, have `DobbyTasks` fill `Parent` for every task entry, and make the test fixture match production.

F2 — MEDIUM, scope — `internal/dobbyengine/gatehold.go:117,247` and `parked.go:188-194`
The Goal's Delivers line says "Every run event the dobby sends carries a class and a delivery", and `docs/overview.md` now says "Every run event a dobby sends its orch carries an event class". The gate-hold `[dobby notice]` line and the parked resume-cap `[dobby notice]` line are run events posted to the orch, but they record no event with a class or delivery. Neither site calls `recordRunEvent` (the `recordRunEvent`/`batchEvent` call sites grep). The `[run watch]` and wait-reminder lines (`runwatch.go:316`, `waitreminder.go:223,248`) are also unclassed. Fix: tag these sites (for example run-notice for the `[dobby notice]` lines, delivery wake), or narrow the overview's and summary's claim to the events D1's table lists.

F3 — LOW, scope — `internal/dobbyengine/landnotice.go:281` (`rememberRuns` Sketch case) and `dobbyengine/doc.go`
D1's table defines `landing` as the landing notice of a run that landed, "bar a motif run's Sketch line". The diff tags the Sketch line with class `landing`, which the answer key excludes; the summary lists it as the writer's own design decision. The delivery stays wake, so nothing behaves differently, but the event record carries a class the table rules out. Fix: give the Sketch line a class other than `landing`, such as `hand-back`, since it always wakes the orch to follow up, or leave it unclassed. Update `doc.go` and the summary to match.

Tool calls: none. Everything came from the inherited context. I created no throwaway repositories.
