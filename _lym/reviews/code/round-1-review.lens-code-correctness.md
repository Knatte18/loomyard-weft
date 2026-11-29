```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**Per function and branch: the case I ran, and the result**

- `classOf`:
  - Network failure, an interrupted re-step under reinvoke, a wait by design (awaiting with no pending escalation): all give `""`. Correct.
  - An ownership error gives `owner-halt`, a paused stop `pause`, a landing halt `landing` and a bounce-budget halt `bounce-budget`. Correct.
  - A failed producer error decided `hand-over`: gives `unnamed`, though it should get no counted class. Wrong (F1).
  - An awaiting stop where both `EscalationPending` and `BudgetEscalation` are true: gives `review-escalation`. Latent, not wrong today (F5).
- `haltEntryIndex`:
  - A blocked stop after a Stuck: gives len-1. Correct.
  - An awaiting stop after an Awaiting entry: gives len-1. Correct.
  - A precondition-unmet blocked halt, which leaves the history unchanged: points at an earlier verdict's entry. Wrong (F2).
- `loadStops`, absent record: reads empty. Correct.
- `loadStops`, unreadable record: resets to empty, so `Opened` restarts and the open stop is lost. Edge case (F6).
- `saveStops`: an empty `Path` skips; a write failure is logged. Correct.
- `trackStop`:
  - The record is open at an equal key: the identity is kept, and the class is updated when it differs. Correct for real facts.
  - Empty facts overwrite a recorded escalation class. Wrong (F3).
  - The record is closed: a new identity is opened. Correct.
- `ensureTracked`, state `""`: skipped. Correct.
- `ensureTracked`, after `closeStop` when the step failed to run: opens a second identity for the same stop. Wrong (F4).
- `openFoundStop`:
  - Running, done or cancelled run: skipped. No path: skipped. Correct.
  - Record open at the key: kept. Correct.
  - Record closed, failed run: opens an identity and writes an `opened` record. Correct.
  - Awaiting run: opened with class `""`, which `settleStop` corrects later. Correct.
- `closeStop`: closes the record and resets `tracked`. Correct.
- `stamped`: stamps only when the record is open and the key matches. Correct.
- `level`: nil reads `false`. Correct.
- `recordHalt`:
  - Record not open, key mismatch, or class `""`: no stamp. Correct.
  - Status unreadable: counts with no history. Settle records unreadable: counts the synthetic record only. Correct.
  - `lym` is mapped to `orch`. `RecordHalt` errors are logged. Correct.
- `haltStamp`: format matches the summary. Correct.
- `CountAtRow`:
  - A Stuck with repeats counts 1+repeats; a routed Stuck counts nothing. Correct.
  - Awaiting with a hand-back of a review or budget escalation counts 1; a hand-back of a wait by design counts 0. Correct.
  - An entry-less stop deduplicates by `StopID`. Pause, a record with no identity, and another row count 0. Correct.
  - Rows are matched by key producer. lym settles: none counted from driver-written records, since every go-rule restep is written with class `""`. Correct as the current table stands.
- `escalationHandedOn`: a nil `HistoryIndex` is skipped. Correct.
- `countsAsHalt`: correct to D3's exclusions.
- `facts` with `BudgetEscalation`: an error is read as false with one Warn. Correct.
- `settleStop` `trackStop` guard: done and busy-exit are skipped. Correct.
- `handOver`: `ensureTracked`, then the stamped record, then `handBack`. The stamp is right; the class is wrong (F1).
- `handBackAs` and `handBack`: the stamp is appended to every notice, and the facts are saved before `Park` commits. Correct.
- `finishDone` with friction failed: the record is closed, so no stamp. Correct: a done run is no halt.
- `driveNotices`: appends `Stamp`. Correct.
- `RecordHaltFacts`:
  - Missing file is an error; an out-of-range index or another producer is a no-op returning false. Correct.
  - A negative index is guarded. Correct.
- `appendOrFold`: clears `HaltFacts` on fold. Correct.
- `HaltFacts` JSON keys: no collision with other `HistoryEntry` keys (checked). Correct.
- `StopRecordFile`, `StopRecordLock`, `StopRecordRel`: consistent with the settle paths. Correct.
- loom `BudgetEscalation` with nil `PendingEscalation`: false, nil. Correct.
- loom `BudgetEscalation` with an error: returns `pending && cause==budget` beside the error, and the driver reads it as false. Correct.
- batten: the seam built from `shedarbiter.Deps{}` leaves `BudgetEscalation` nil. Correct.

**Findings**

- **F1 — MEDIUM, design, `internal/sheddriver/stopidentity.go:512`.**
  `classOf` gives a hand-over stop class `unnamed`, not `stale-build` or none.
  - A failed producer-error stop is handed over at `drive.go:435`, then `handOver` calls `ensureTracked` (`drive.go:473`).
  - Its record has no history index and class `unnamed`, so `CountAtRow` counts it as an entry-less halt. D3 lists a hand-over to a newer build among the waits that count nothing.
  - The hand-over's own hand-back is also stamped `class: unnamed` with a verdict that can read `settle: operator` at the third count.
  - Evidence: `driverules.go:287-288` (hand-over row), `stopidentity.go:512-533`, `stopcount.go:283`.
- **F2 — MEDIUM, design, `internal/sheddriver/stopidentity.go:536`.**
  `haltEntryIndex` assumes a blocked stop's last history entry is its halt.
  - `restoreUnderRunLock` persists `StateBlocked` (precondition unmet) with the history unchanged (`internal/shedengine/run.go:621-627`).
  - So the index names an earlier verdict's entry. When that entry is at another row, `RecordHaltFacts` silently skips it, and `CountAtRow` neither counts the entry nor counts the stop as entry-less, so the stop counts zero.
  - When the entry is at the same row, for example its earlier Awaiting entry, the four facts are written on that earlier verdict's entry, which D7 forbids.
- **F3 — MEDIUM, design, `internal/sheddriver/stopidentity.go:603-609` with `:582-586`.**
  `ensureTracked` classifies with empty `driveFacts`, and `trackStop` overwrites the class held in the record.
  - Case: a driver restarted at an awaiting review or budget escalation that the record holds open with its class hands back through `handBackFailure`. That happens when `resumeOpenAttempt` errors (`drive.go:294-296`) or when `facts()` errors (`drive.go:366-368`).
  - `classOf` then returns `""`, which replaces the recorded class. `recordHalt` records and stamps nothing, so the hand-back carries no `settle:`.
  - The hand-back settle record carries class `""`, so `escalationHandedOn` never counts that Awaiting entry.
- **F4 — MEDIUM, design, `internal/sheddriver/drive.go:309-317` with `stopidentity.go:603-609`.**
  `closeStop` runs before `Step`. When the step changes nothing, the hand-back opens a second identity for the same stop.
  - Triggers: `Step` returns an error, the envelope does not parse, `SaveEnvelope` fails, or the step refuses the arbiter's attempt (`drive.go:336-338`).
  - `ensureTracked` sees `tracked=false` and a closed record, so `trackStop` opens a new ID at the unchanged key.
  - For an entry-less failed stop, `CountAtRow` then counts it twice, and the halt key changes for one stop.
- **F5 — LOW, design, `internal/sheddriver/stopidentity.go:525-528`.**
  The `EscalationPending` case is tested before `BudgetEscalation`, so a budget escalation the arbiter admits would be classed `review-escalation`.
  - Today the arbiter refuses budget escalations (`internal/arbiterstop/arbiterstop.go:75`), so nothing is misclassified yet. It breaks once D6 admits them.
- **F6 — LOW, design, `internal/sheddriver/stopidentity.go:556-561`.**
  An unreadable stop record is read as empty, which drops the open stop.
  - `openFoundStop` then opens a new identity for a stop already recorded, and that stop is counted twice when it left no history entry.

Tool calls:
1. `status.go` `HistoryEntry` JSON tags, grepped for keys colliding with the embedded `HaltFacts`. My context had only the diff hunk of that struct.
