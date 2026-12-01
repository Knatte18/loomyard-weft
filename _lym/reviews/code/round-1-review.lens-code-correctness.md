```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness review of each function and branch the diff adds or changes.

**What I checked, case by case:**

- `gatherBatch` defer, `finalize_gather.go:51`: the first poll finds no run due, own entry missing or a full batch, and returns at once, under the production clock `time.Now` (`landingdeps.go:392`). **Wrong.** `start` and the deferred `gather.Now()` differ by however long the reads took, from microseconds to seconds, so `recordWait`'s `to.After(from)` passes. A `landing_batch` wait is appended to the run's record although the run waited for no one.
- Cancelled or failed `gatherBatch` (cancel ending, failed `Sleep`, failed read): the wait so far is recorded. Correct.
- `recordWait` with an empty `RecordsDir`, zero length, or a failed `Append`: skips, skips, and logs a Warn without stopping the landing. Correct by its contract.
- `pastLastReview`:
  - `Current` empty: the first row, index 0, which is below the review row's index, so false. Correct.
  - `Rows` nil because the recipe is unknown: -1 > -1 is false. Correct, and `timeToFinalize` already gave false.
  - pawl, with `LastReviewRow` empty: any known row has index ≥ 0 > -1, so true. Correct.
  - A current row not in `Rows`: false, which matches `timeToFinalize`. Correct.
  - At the review row, `Code-Burler-Fix` looping back to `Code-Bouncer`: false. Correct.
  - At `Drift-Recheck`: true. Matches the summary.
- `LastReviewRow`:
  - darn, sampler, jacquard: `Code-Burler-Fix`.
  - tapestry: its `Motif` and `Jacquard` blocks expand to Discussion-, Plan- and Code-Review, and the last of those is `Code-Burler-Fix`. Within this recipe it is the last occurrence of a unique name.
  - hardener: `Harden-Burler-Fix`. pawl: empty. Unknown recipe: error.
  
  All correct.
- `readGatherRun` when `LastReviewRow` errors: the error is dropped and the row becomes "". `RowNames` fails on the same recipe, so `Rows` is nil and the run is not waited for. Correct.
- `ensure` stretches:
  - Holder A, then a queued turn, then that run holding: OnWait gives `parent_lock`, then `lock_queue`, then `parent_lock`, each bounded by the previous `now`, and the end comes from `ended`. Correct.
  - Granted on the first try: no OnWait and no stretch. Correct.
  - Paused, cancelled, or the record is unreadable: the last stretch is closed at `ended`. Correct.
- `lockWaitKind`: the zero Owner (lock free, another run's turn first) gives `lock_queue`. Anything else gives `parent_lock`. Correct, per the real-store test.
- `parentMergeTip` through `fz.guard`, a value copy: it keeps `onWaitEnd`, so the pre-merge lock wait is recorded. Correct.
- `landingwait.Append` on a missing file and directory, then on a file with an unknown key: it creates both and keeps the key. `Parse` on malformed JSON returns an error. Correct.
- `readLandingWaits`:
  - File absent: no waits.
  - File won't decode: a finding, with no waits.
  - Unknown kind: a finding, and the wait is skipped.
  - Repository read failure: an error.
  
  All correct. On the landed path the receiver is `&rows[i]`, so the waits land on the slice element.
- `runWaits` with landing waits: truncated to whole seconds, clipped to the span, sleep taken out, counted after halt in crediting order, and in `inactive`. Correct.
- `selectPairRuns` and `readPairRecords`:
  - Live, no seed: skipped silently, as before.
  - Live, seed won't decode: a finding, as before.
  - Not live and not done: an abandoned finding, as before.
  - Not live, done, selected recipe: finished. This is the intended change.
  - A done run whose recipe is not selected: not live gives abandoned, live is skipped silently. Same as before.
  - Not live and a repository read fails for real: this now aborts the report with an error. Before, the branch was marked abandoned without being read. This is an error path the diff tightens; it may be deliberate, so I report it as a NIT.
- `timeRun` for a finished row: no snapshot tail, the span closes at the latest stamp, and the state is `finished`. `runAttempts` and `movedOnBy` follow the landed branch. Correct.

**Findings:**

1. **MEDIUM, design.** `internal/landingshed/finalize_gather.go:51`: the deferred `recordWait(landingwait.KindBatch, start, gather.Now())` runs on every return after `start`.
   - Under the real clock, every Finalize that enters the batch wait records a `landing_batch` wait, even when the first poll ends it with no run due, no own entry, a full batch or a pause.
   - The `Gather.Runs` and queue reads can take more than a second, so the report then counts phantom batch-wait seconds, and every Finalize writes the tracked record.
   - This contradicts `TestGatherBatch`'s own claim ("a wait that did not leaves no record", `finalize_gather_test.go:287`) and the change description.
   - The test passes only because its fake clock does not move between `start` and the defer.
   - Fix: record only when the loop slept at least once (for example, `waitedFor != nil`), or use `start` as `to` when nothing was waited for.
   - Evidence: `finalize_gather.go:50-84`, `landingdeps.go:392` (`Now: time.Now`), `finalize.go:854`.

2. **NIT, design.** `internal/reportengine/timing.go:275-283` (`selectPairRuns`): `readPairRecords` now runs before the liveness check.
   - A repository read failure on a branch with no live pair, which used to be left out as abandoned without any read, now fails the whole report.
   - Evidence: the removed lines 1035-1037 and the added 1040-1058 in the diff.

Tool calls:
- Listed the tapestry recipe's rows and the lock attempt's holder lines in `acquire.go`, to confirm that a tapestry run's expanded rows have a unique last review row. My context held only tapestry's block rows, because the earlier grep had matched nothing.
