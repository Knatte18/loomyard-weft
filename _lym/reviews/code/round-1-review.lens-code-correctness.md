```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function or branch the diff adds or changes against a concrete case.

**Cases run**
- `hubevents.Important`, case: a driver's go-rule `KindSettle` (actor `go-rule`, What "driver restep at blocked of Weave: …"). Result: marked important through `importantKinds`. Not correct against D8; see F2.
- `Important`, case: a dobby `KindTriage` line. Result: important. Not correct against D8; see F2.
- `Important`, case: an event of class `lym-settle` from a run notice. Result: important. Correct.
- `Important`, case: an orch `KindChase`. Result: routine. Correct.
- `Important`, case: a board write by actor `ly:x:arbiter-2`, then by `ly:DOBBY`. Results: important, then routine. Correct.
- `Important`, case: an older line with empty class and actor. Result: falls to `callerOf("")`, which gives `operator`, so a board write reads important. Acceptable: an empty actor is the operator.
- `callerOf`, case: a bare `tackler`, then `ly:a:driver`. Results: `tackler`, then `driver`. Correct.
- `ReportFlushWhat` and `ReportFlushIDs`, cases: no ids, then the ids `a1` and `b2`, then an older flush with no colon. Results: no ids reads back nil, the two ids round-trip, the older flush gives nil. Correct. Ids come from hex `newID`, so a separator inside an id cannot occur.
- `RenderDigestFile`, cases: an empty record, then only routine events, then an event exactly 24h before the newest. Results: the "holds no event" text, the "No important event" text, and the boundary event kept because the check is `Before(opens)`. Correct.
- `groupDigestEvents`, case: a handle-only event plus a slug-and-handle event of the same entry. Result: two groups. Minor; every writer in context sets the slug, so this is no finding.
- `Recorder.write`, case: the digest write fails. Result: logged, then the record is committed. Correct per PATTERN-hub-events.
- `Recorder.write`, case: the prune branch. Result: `written` holds the kept lines plus the added ones. Correct.
- `Recorder.commit`, case: digest.md is absent because its write failed. Not checked: whether `CommitPathsHeld` tolerates an absent path. The first append's write normally creates the file.
- `Replayer.Claims`, case: digest.md. Result: true, and no other replayer claims it. Correct.
- `Replayer.Apply`, case: the record merges but the digest write fails. Result: the whole replay errors. See F3.
- `Replayer.Apply`, case: a commit holding digest.md alone. Result: no record change, so Empty, and origin's digest is kept. Correct.
- `digestDeliveries`, case: an event with no class, then a flush naming an id outside the span. Results: not counted, then not counted. Correct.
- `ComputeDigest`, case: the important-only flag with a lym-settle event. Result: shown under Chosen with its class. Correct.
- `computeOrchSettles` and `settleTimeOf`, case: a hand-back at index 0 where the next entry is a Weave that started 1 min later and finished 40 min later. Result: 40 min. Wrong; see F1.
- `computeOrchSettles`, case: two hand-back records for one stop. Result: both counted. See F4.
- `computeOrchSettles`, case: a `haltChaseMin` of 0. Result: no over-chase counted. Correct.
- `computeOrchSettles`, case: an empty class, then a non-parent settler. Results: both left out. Correct.
- `medianSeconds`, case: no values. Result: nil. Correct.
- `reportcli` convergence, case: a prime beam config with an invalid key unrelated to `halt_chase_min`. Result: the whole report fails. See F5.
- `NoteView.covered`, cases: at `full`, a skip flag on a bug note, then an enhancement note with `triage_types` of `[bug]`; at `halts`, a skip flag. Results: left out, then covered, then covered as before. Correct.
- `normalizeTask`, cases: a skip flag on a note, then the note becomes a task, then a skip reason of spaces. Results: trimmed, then dropped, then stored empty. Correct.
- `reportFlush`, case: four listed events. Result: the what names four ids. Correct.

**Findings**

- **F1 — BLOCKING, design.**
  - Location: `internal/reportengine/orchsettles.go`, `settleTimeOf`.
  - Summary: the settle time runs to the next entry's `entryStamp`, which is its `LastAt`, or else its `At`. That is when the next step's verdict was recorded, so each orch settle time includes the whole run time of the next step, and folded repeats push it later still. The moment the stop was moved on is the next entry's `StartedAt`. The figure overstates the median and the over-chase count.
  - Evidence:
    - `internal/shedengine/status.go:85-90`: `At` is when the verdict was recorded, and `StartedAt` is when the producer call began.
    - `internal/shedengine/status.go:106-108`: `LastAt`.
    - `internal/reportengine/timingspans.go:181-189`: `entryStamp` prefers `LastAt`.
    - `orchsettles.go`: `settleTimeOf` returns `stamp.Sub(record.At)`.
- **F2 — BLOCKING, design.**
  - Location: `internal/hubevents/importance.go`, `importantKinds`.
  - Summary: every `KindSettle` and `KindTriage` event is marked important. The loom and batten drivers record a `KindSettle` hub event for every settle record, with the actor set to `record.Settler`. That includes go-rule resteps, verify-retries, busy-exits, running-exits and moves, and the triage event is the dobby's routine triage mail. digest.md and `--important` therefore fill with the progress lines D8 says to leave out. D8 keeps only the calls of the arbiter, tackler, piecer, orch and operator.
  - Evidence:
    - `internal/sheddriver/settle.go:48-55`: every appended record goes to `RecordSettlement`.
    - `internal/loomcli/drivewiring.go:247-251` and `internal/battencli/drive.go:267-271`: `Actor: record.Settler`, `Kind: KindSettle`.
    - `internal/dobbyengine/triage.go:343`: the triage event.
- **F3 — LOW, design.**
  - Location: `internal/hubevents/replayer.go:73-75`.
  - Summary: a digest.md write failure after the record merged fails the whole by-entry replay, and with it the Bolt sync. An append, by contrast, logs and goes on. A derived file can therefore block pushing the record.
  - Evidence: the `replayer.go` `Apply` tail; `internal/fabricengine/replay.go:733-736`, where an Apply error fails the action; `record.go`, where `write` logs the digest failure.
- **F4 — LOW, design.**
  - Location: `internal/reportengine/orchsettles.go`, `computeOrchSettles`.
  - Summary: two parent hand-back records naming the same stop are each counted as a separate orch settle, each timed to the same next entry. This happens when a hand-back repeats at one history index, such as a folded stuck entry. Nothing dedupes by `StopID` or history index.
  - Evidence: the loop over `source.records` in `orchsettles.go`; `shedrun/settle.go:54-59`, the `StopID` and `HistoryIndex` fields.
- **F5 — LOW, design.**
  - Location: `internal/reportcli/cli.go:146-150`.
  - Summary: convergence now fails outright when `dobbyengine.LoadConfig` refuses the prime's beam config. It refuses for any invalid beam key, such as a negative `max_runs`, not only `halt_chase_min`. A read-only report that worked before now fails over a setting it does not use.
  - Evidence: `internal/dobbyengine/config.go:229-262`, which validates many keys.

**Tool calls**
- `internal/hubevents/record.go:125-200`: to read `write`'s full body and the variables around the digest render, since my context had only the diff hunk.

I created no throwaway repository.
