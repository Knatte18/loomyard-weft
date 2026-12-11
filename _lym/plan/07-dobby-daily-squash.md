# Card 7 — dobby-daily-squash

**Create:**
- `plan:internal/dobbyengine#BoltSquashDeps` -> `type BoltSquashDeps struct`
- `plan:internal/dobbyengine#BoltSquashReport` -> `type BoltSquashReport struct`
- `plan:internal/dobbyengine#BoltSquashFold` -> `type BoltSquashFold struct`
- `plan:internal/dobbyengine#BoltSquashState` -> `type BoltSquashState struct`
- `plan:internal/dobbyengine#BoltSquashSquashed` -> `const BoltSquashSquashed = "squashed"`
- `plan:internal/dobbyengine#BoltSquashNothing` -> `const BoltSquashNothing = "nothing to fold"`
- `plan:internal/dobbyengine#BoltSquashLeaseRefused` -> `const BoltSquashLeaseRefused = "lease refused"`
- `plan:internal/dobbyengine#BoltSquashRefused` -> `const BoltSquashRefused = "refused"`
- `plan:internal/dobbyengine#BoltSquashFailed` -> `const BoltSquashFailed = "failed"`
- `plan:internal/dobbyengine#boltSquashRetry` -> `const boltSquashRetry = time.Hour`
- `plan:internal/dobbyengine#boltSquashOutcome` -> `type boltSquashOutcome struct`
- `plan:internal/dobbyengine#boltSquashDue` -> `func boltSquashDue(squash BoltSquashState, now time.Time) bool`
- `plan:internal/dobbyengine#daemon.squashBoard` -> `func (d *daemon) squashBoard(ctx context.Context, now time.Time) error`
- `plan:internal/dobbyengine#daemon.finishBoltSquash` -> `func (d *daemon) finishBoltSquash(outcome boltSquashOutcome) error`
- `plan:internal/dobbyengine#boltSquashHarness` -> `type boltSquashHarness struct`
- `plan:internal/dobbyengine#newBoltSquashHarness` -> `func newBoltSquashHarness(t *testing.T) *boltSquashHarness`
- `plan:internal/dobbyengine#TestSquashBoardDaily` -> `func TestSquashBoardDaily(t *testing.T)`
- `internal/dobbyengine/boltsquash_test.go`

**Edit:**
- `internal/dobbyengine#Deps`
- `internal/dobbyengine#State`
- `internal/dobbyengine#daemon`
- `internal/dobbyengine#daemon.tick`
- `internal/dobbyengine#daemon.loop`
- `internal/dobbyengine/doc.go`
- `docs/overview.md`

**Uses:**
- `plan:internal/hubevents#KindBoltSquash`
- `internal/dobbyengine#daemon.recordEvent`
- `internal/dobbyengine#daemon.logLine`
- `internal/dobbyengine#newCacheTrimHarness`

**After:**
- `6-squash-event-kind`

**Intent:** Carry out D4 and D8 in the prime dobby: a daily job beside the build cache trim, in a new `internal/dobbyengine/boltsquash.go`.

Seams. `Deps` gains `BoltSquash BoltSquashDeps`, which the hub wiring gives the prime's dobby alone; a nil `BoltSquash.Squash` runs no job, and a nil `BoltSquash.Enabled` reads as the switch off, so a hand-built receiver never reaches the verb unswitched.
`BoltSquashDeps` holds `Enabled func() (bool, error)`, the read of `fabric.bolt_squash`, and `Squash func(ctx context.Context, now time.Time) (BoltSquashReport, error)`, the fabric verb.
`BoltSquashReport` holds `Outcome` (one of the five outcome constants, the names D8 lists), `Folds []BoltSquashFold{Value, Commits}`, `OldTip` and `NewTip`.
The job reads ownership through the existing `Deps.Owner`, which on the prime's dobby answers the hub's root owner through `boardengine.OwnedElsewhere`; a nil `Owner` reads as owned by no other machine, so a hub with no prime owner lets every machine try.
It reads the hub's pause through the existing `Deps.PauseCovers("")`, which only a hub-scoped pause entry covers.

State. `State` gains `BoltSquash BoltSquashState` under `bolt_squash`, kept in the same record as the cache trim's, one per hub on each machine.
`BoltSquashState` holds `LastAttempt` (when the last attempt started), `DoneDay` (the UTC day an attempt pushed a squash or found nothing to fold), `Outcome` and `OutcomeDay` (the last attempt's outcome and its UTC day).

The job. `daemon.squashBoard` runs each tick right after the build cache trim, through `stepFailed` with its own `boltSquashFailures` episode, whatever hold stands, as the trim does:
- A finished attempt in flight is handed to `finishBoltSquash`; one still running ends the step, so one attempt runs at a time.
- `boltSquashDue` reads the state: not due once `DoneDay` is now's UTC day; due when no attempt ran yet, when the last attempt started on an earlier UTC day, or when `boltSquashRetry` has passed since it.
  So the first tick of a new UTC day attempts, and an attempt that did not end the day is tried again at most once an hour that day.
- A due attempt then needs `Enabled` true, `Owner` not elsewhere and no hub pause; any of them stops it before the start is recorded, and a read error is the step's error.
  Bound: with the switch off, no attempt reaches the verb and nothing rewrites the board branch.
  The pause is read once, at the attempt's start; an attempt already in flight runs to its end.
- The start is recorded as `LastAttempt` before the verb runs, and the verb runs on its own goroutine, as the trim does, so its network steps hold no tick.
  The loop's binary check waits for an attempt in flight beside a teardown and a trim, so a re-exec never cuts one short; `daemon.loop`'s condition and its comment name it.

`finishBoltSquash` takes the verb's report and error; a report with no outcome reads as `BoltSquashFailed`.
- `BoltSquashSquashed` and `BoltSquashNothing` set `DoneDay` to the attempt's UTC day; any other outcome leaves the day open for the hourly retry.
- When the outcome differs from `Outcome`, or `OutcomeDay` is not the attempt's day, it records one event of kind `hubevents.KindBoltSquash` through `recordEvent`, with no run slug.
  Its what names the outcome, each fold as `<value> (<n> commits)`, the old and new tips, and the error's text when there is one.
  `Outcome` and `OutcomeDay` then take the attempt's, so a repeated outcome on the same day records nothing, and a day's first attempt always records.
- It writes one dobby log line per attempt, through `logLine`, naming the outcome.

`daemon` gains `boltSquash <-chan boltSquashOutcome` and `boltSquashFailures logger.Episode`; `daemon.tick` adds the step after the cache trim's line.
`loop.go` stays under the 1000-line cap of PATTERN-file-length.

Docs. `dobbyengine/doc.go` gains a section, `The board squash:`, after the build cache trim's, with the rules above, and the hub events section's list of what the dobby writes names the squash attempt.
The tenter policy watch's line saying it runs right after the build cache trim now names the board squash instead.
`docs/overview.md`'s `internal/dobbyengine/` tree row and its paragraph on the prime dobby's daily work (beside the build cache trim) name the daily squash of the board branch behind `fabric.bolt_squash`.

Test: `TestSquashBoardDaily` in the new `internal/dobbyengine/boltsquash_test.go`, which is tier0, over `boltSquashHarness`: a daemon with a temp state record, built as `newCacheTrimHarness` builds its own, with fakes for `Enabled`, `Squash` (returning a set report and error and counting calls), `Owner`, `PauseCovers` and `RecordEvents` (keeping the drafts).
Its step runs `squashBoard`, waits for the attempt in flight and runs `squashBoard` again so the outcome is finished. Subtests:
- `AnAttemptRunsOnlyWithTheSwitchOnTheRootNotOwnedElsewhereAndTheHubNotPaused`, a table: switch off, owned elsewhere, hub paused each start no attempt; all clear starts one.
- `APushedSquashOrNothingToFoldEndsTheDay`, a table over the two outcomes: a later tick that day, two hours on, starts none, and the first tick of the next UTC day starts one.
- `ALeaseRefusalIsTriedAgainWithinTheDayAtMostHourly`: a tick 30 minutes after a lease refusal starts none, one 61 minutes after starts one.
- `AChangedOutcomeRecordsOneEventAndARepeatRecordsNone`: lease refused, lease refused, then squashed on one day, then squashed again at the next UTC day's first tick, record three drafts of kind `hubevents.KindBoltSquash`, with the exact whats of a literal report's folds and tips.
  The next day's squash repeats the day before's last outcome, so only the `OutcomeDay` comparison records it: a job that compared the outcome alone would record two.
The test adds about 0.3 seconds to one tier0 run.

**ImpactSummary:** One new prime-only Deps seam, one State key and one tick step; existing steps, their order and their state keys are unchanged, and a dobby wired without the seam does nothing new.

**Commit:** 7: Run the board squash daily from the prime dobby and record each changed outcome
