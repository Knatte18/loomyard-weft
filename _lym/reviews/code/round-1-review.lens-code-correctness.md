```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes against a concrete input.

**Functions and branches, the case run, and the result**

- `offerPiecer`:
  - With a nil `Shuttle`, `Resolve` or `Level`, or an empty `PairDir`, it returns false and the line goes to the orch. Correct.
  - With a `Level` that fails, `Decide(ActionPiecerStart, level, false)` reads the unread column (off), answers none and returns false. Correct.
  - At `halts` the verdict is none, so it returns false. Correct.
  - When the state record does not read, it logs a failure episode and returns false, so the line goes to the orch. Correct.
  - When a piecer for the same slug and key is already in flight, it returns true and no line goes. Correct.
  - When the stop is stale, it returns true and the line is suppressed. Correct. The stop is compared with a child read in the same tick, so in practice this drop almost never fires. The result is still not wrong.
  - When `startPiecer` fails, it returns false and the line goes to the orch. Correct.
- `startPiecer`:
  - A `LoadConfig` or `Resolve` error, or an engine or nearest-orch error, returns an error and nothing starts. Correct.
  - `RemoveAll` clears a stale verdict from a reused stop directory. Correct.
  - A `Start` error leaves an empty attempt directory and returns false. Harmless.
  - An `UpdateState` error stops the strand and returns an error, so no piecer runs unrecorded. Correct.
- `piecerVerbsAt` at `full` gives all five verbs; at any other level it gives none, and the caller then returns false. Correct.
- `piecerTakesStall` with a batten run, or with a question or halt stall, returns false. Correct.
- `stopMovedOn`:
  - A `ReadChild` error returns `(false, false)` and the stop is kept. Correct.
  - A child that is not found reads as moved. Correct.
  - A `HistoryLen` that changed reads as moved. Correct.
- `piecerStep`: a nil `Shuttle` returns at once; a state record that does not read is logged. Correct. It runs on every scheduling tick, not only on probe ticks; see finding 1.
- `settlePiecer`:
  - A settled verdict stops the strand, records the call, then drops the piecer. Correct, but if the drop fails, every later tick records the call again; see finding 3.
  - An escalate, a verdict that does not read, and a passed deadline each stop the strand and hand the stop on. Correct.
  - No verdict before the deadline does nothing. Correct.
- `readPiecerVerdict`:
  - A missing file reads as not written. Correct.
  - A settled verdict with an empty verb, or with `cancel`, is refused. Correct.
  - A settled verdict with no why is refused, and so is an escalate with no question. Correct.
  - An unknown verdict is refused. Correct.
  - A file read while the piecer is still writing it can give a partial YAML, which is refused, and the stop is handed on early; see finding 4.
- `recordPiecerSettle`:
  - When delivery is batched and the append succeeds, it returns. Correct.
  - When the batched append fails, it falls back to the line. Correct.
  - When the line send fails, it records the event as a wake anyway; see finding 2.
- `handOnPiecerStop`:
  - A stale stop is dropped. Correct.
  - With a nil `s.Runs`, the code guards it. Correct.
  - A stall missing from `Severe.Stalls` changes nothing. Correct.
  - An `UpdateState` error is logged, and the next tick hands the stop on again. Correct.
  - A chase's `ChasedAt` is reset to the hand-on time. Correct: it runs after `severeHalts` in the same tick, and `saveSevere` writes only the run's `Severe`, so the appended `Piecers` and the reset survive.
- `sendOwedLine`:
  - On success it records the event as a wake and drops the piecer. Correct.
  - On failure it counts the attempt and drops the line after three; see finding 1.
- `sendPiecerLine`: with a nil `Orch` or `Post` seam it returns `ErrNoOrchStrand`. Correct.
- `piecerInFlight`: a state record that does not read counts as no piecer, so the severe post may go. Acceptable.
- `chaseStall`, new branch: when a piecer takes the stall, `ChasedAt` is set and no line or chase event goes. Correct. The post branch skips the post while a piecer is in flight. Correct.
- `runNotice`, new order: the piecer is offered before batching and before the post. Correct, and a key the piecer took is kept, so the notice is not sent twice.
- `LoadConfig`: a `beam.piecer_timeout_min` of 0 is refused, and 1 passes. Correct.
- `dobbyPiecerDeps` and the moved describe wiring are unchanged in behaviour. Correct.

**Findings**

1. **MEDIUM, design.** `internal/dobbyengine/piecer.go:677` (`sendOwedLine`, `piecerStep`): a stop a piecer handed on is dropped after three failed sends, but those sends span about three seconds, not three probe ticks. A short creel or orch outage therefore loses the stop for good.
   - `piecerStep` runs on every scheduling tick (`internal/dobbyengine/loop.go:862`), and it sets `d.busy` to keep the loop at its fastest cadence.
   - Run notices count `runNoticeMaxAttempts` (3) over probe ticks only (`internal/dobbyengine/runnotice.go:431`, the `severeHalts` and `runNotices` gate on `probeDue`).
   - A run notice's key is already kept, so the notice is never sent again; the orch never hears of the stop.
   - Fix: count or gate the owed-line attempts on probe ticks only, as run notices do.

2. **LOW, design.** `internal/dobbyengine/piecer.go:627-633` (`recordPiecerSettle`): when the `[dobby piecer]` line fails to send, the event is still recorded with delivery `wake`. The record then claims the orch was woken when it was not, and the batched report will not list the settle either.
   - `chaseStall` records its event only when the send succeeded (`internal/dobbyengine/severe.go`, in `chaseStall` after `sendOrch`).
   - Fix: record it as batched, or with no wake delivery, when the send failed.

3. **LOW, design.** `internal/dobbyengine/piecer.go:559-563` and `:733` (`settlePiecer` with `dropPiecer`): if `UpdateState` fails when the piecer is dropped, the next tick reads the settled verdict again. Every tick then stops the strand again, appends another lym-settle event (an append commits under the board lock) and may send the line again, until a write succeeds. The `dropPiecer` doc admits "the next tick settles it again" but not the duplicate events and lines.

4. **LOW, design.** `internal/dobbyengine/piecer.go:580-591` (`readPiecerVerdict`, read every tick by `settlePiecer`): a verdict file read while the piecer is still writing it may parse as a partial YAML, for example `verdict: settled` without its `why`. That is refused as "does not read", so the stop is handed on to the orch and the strand is stopped before the piecer finishes. Nothing confirms the agent has finished writing, such as an atomic rename or the strand's end.

**Tool calls**

- `loop.go` tick block and the severe step's `UpdateState` sites: my context lacked whether `piecerStep` runs only on probe ticks, and whether `severeHalts` writes the whole state, which would overwrite the appended `Piecers`.
- `severe.go` `saveSevere`, and the uses of `busy` in `loop.go`: to confirm `severeHalts` saves partially and how `busy` drives the tick cadence.
- `loop.go` probe cadence and `runNoticeMaxAttempts`: to compare the owed-line retry bound with the run notices'.

I created no throwaway repositories.
