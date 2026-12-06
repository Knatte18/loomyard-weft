```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete inputs.

**Branches checked:**
- **`stopAndConclude`, stop succeeds, valid resume verdict:** runs `stop`, then `conclude`, which returns the resume envelope. Correct.
- **`stopAndConclude`, stop returns an error:** logs a Warn, then concludes. The verdict stands and the strand stays as it was before the change. Correct, and the doc comment says so.
- **`stopAndConclude`, unparseable verdict (`verdictErr != nil`):** the stop runs, then `conclude` returns hand-back `CauseUnparseable`. Correct: the tackler wrote a file, so its turn is over.
- **`concludeWait`, first pass after a fresh spawn's Wait returns Done with a verdict:** `stop` is `run.Stop`. `Run.Stop` reads a terminal record, writes nothing because `updateRunState` maps `errLeaveRunRecord` to nil, then calls `removeStrandIfPresent`, which removes the live idle strand. Correct, and the recorded outcome stays `done` (`stop.go:58-73`, `rundir.go:261`).
- **`concludeWait`, verdict on disk but `waitErr != nil`:** the verdict wins and the strand is stopped through `stop`. Correct.
- **`concludeWait`, after a timeout re-attach that finds the run:** `stop` is now `StopStrand(guid)`. When `guid` was empty it takes `result.StrandGUID`. On the next pass the verdict is found and `StopStrand` stops that strand. Correct.
- **`concludeWait`, re-attach returns not-found (`tackler.go:327-328`):** calls `conclude` with no stop. Not changed by the diff, but it reads a verdict file without a stop. See finding 1.
- **`attachAndConclude`, not-found (`tackler.go:193-194`):** same shape as the previous branch, outside the diff. See finding 1.
- **`settleExisting`, verdict on disk, normal attempt `old-guid`:** `StopStrand("old-guid")`. `recordStop` leaves a terminal record alone, or marks a running record stopped unless its output files all exist (`stopOutcome`, `stop.go:24`). The verdict exists, so the record keeps `running`, then the strand is removed. Correct; the recorded outcome does not turn into stopped.
- **`settleExisting`, verdict on disk, guid owned by the in-flight marker:** uses `attempt.StrandGUID` and ignores the marker's guid, unlike the rest of the function (`tackler.go:165-169`). See finding 2.
- **`settleExisting`, verdict on disk, `attempt.StrandGUID` empty (driver died between Start and `recordStartedTackler`):** `StopStrand("")` reaches `FindRun` and then `removeStrandIfPresent(reed, "")`, which matches no strand and returns nil. The verdict concludes and the live strand is left. Harmless, but it does not end the strand; this is part of finding 2.
- **Stop count:** I found no path that stops twice before concluding. Each verdict path makes exactly one `stop()` call, and the failure paths are unchanged.

**Findings:**

1. **LOW · design · `internal/sheddriver/tackler.go:194` and `:328`.** Both not-found branches call `conclude(attempt)` without a stop. A verdict written in the gap between the loop's verdict check and the attach is concluded, and the strand is left if its record already reads terminal. The window is narrow: the record turns terminal only when a Wait has run. A `StopStrand(guid)` there is safe, because `removeStrandIfPresent` removes only a removable strand. Evidence: `tackler.go:193-194` and `:327-329`; `attach.go:200-206` (not attachable gives not-found).

2. **LOW · design · `internal/sheddriver/tackler.go:159`.** The verdict-on-disk branch of `settleExisting` stops `attempt.StrandGUID`. The rest of the function prefers the marker's guid when the marker belongs to this attempt (`tackler.go:165-169`). The two can differ: if `attempt.StrandGUID` was empty and `concludeWait` later wrote the marker with `result.StrandGUID` through `extendDeadline` (`tackler.go:318, 330-331, 376`), a re-run with the verdict on disk calls `StopStrand("")`. That matches nothing, and the tackler's strand stays live. The fix is to read the marker first and stop the guid it names when the marker belongs to this attempt. Evidence: `tackler.go:158-169, 376`; `stop.go:162-170, 274-276`.

Tool calls:
- Read `FindRun` in `internal/shuttleengine/rundir.go`, to trace `StopStrand` with an empty guid; my context did not have `FindRun`.
