```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, using concrete inputs and the failure of each call.

**Per function or branch: case run, verdict**

- `checkDarnRecord` with `DarnRecordRefusal` (decision.go:508ff, loomcore/decisionrecord.go:44–114). Cases run:
  - working read fails with ENOENT and `currentRow==""`: no committed read, the start refusal. Correct, same as before.
  - ENOENT at Preflight or at the record row: the resume refusal, with no committed read. Correct.
  - ENOENT past the row, and `committed()` errors: the error is returned. Correct.
  - ENOENT past the row, committed found: the restore refusal; with none found, the goto refusal. Correct.
  - Working read fails with another error: that error is returned. Correct.
  - Working copy found, not committed, pending or past the row: the matching uncommitted refusal. Correct.
  - Found and committed but bytes differ: `DecisionWayDiffers`, and history is not read. Correct.
  - Equal and `history()` errors: the error is returned. Correct.
  - Equal with lost findings: the joined findings. Correct.
  - Equal with none: an empty refusal. Correct.
  - Read order is unchanged: working copy, then committed copy, then history.
- `decisionEntries` / `DecisionEntries`. Cases run:
  - `aheadAlign` set: returned as told. Correct.
  - From empty with a blank decision: the `--decision` refusal. Correct.
  - Partial pattern form, and a withdraws action with text: the pattern refusal. Correct.
  - From set with one flag set: refused, and the file is not read (`ReadsFrom` is false). Correct, the same raw `!= ""` test as before.
  - From set and the read errors: the read refusal. Correct.
  - Trailing `]`, `[]`, an unknown key, an empty rationale, a duplicate title after trimming, a duplicate pattern ID: each refuses with the same words. Correct.
  - Zero `WithdrawsAction`: the partial-form clauses still catch every text-only case. Correct.
- `DropsCreateRefusal`:
  - nil targets: empty.
  - 2 entries: the "several" refusal.
  - A backtick or a blank target: the shape refusal.
  - Correct in each case, and the exported way-forward text is unchanged.
- `recordHistory` / `RecordHistoryFrom`. Cases run:
  - No trailers: every version.
  - A trailer for another record, then one for this record: the cut is at the first sum match at or before its position.
  - A trailer for this record whose sum matches nothing: the loop breaks and every version comes back. The old code fell back the same way: `newestReplaceOf` took only the newest match.
  - A malformed value: skipped.
  - An error from `TrailerCommits` or from the history read: returned.
  - Correct.
- `RecordReplacedValue`, `ParseRecordReplaced` and `SHA256Hex`: the same format, and 2 or 4 fields give `ok=false`. Correct.
- `prePushCheckOf.skip` / `PushCheckSkips`. Cases run:
  - `SkipGit`: true, with nothing read.
  - Prime read error: `false, err`.
  - Prime: true.
  - Pause covers the run: true, with no status read.
  - Status read error: `false, err`.
  - No status file (zero status): false.
  - Finalize and running: true. Finalize and done: false.
  - Correct, and the options are still read when `skip` is called.
- `guard` / `PushStopActionOf`:
  - owned, with and without a pusher: halt and post.
  - pusher with rescue: goes on.
  - non-pusher with rescue: halt.
  - plain stop: pause.
  - Each matches the old if-chain.
- `PrePushPauseNotice`: the pause error is checked first, then `!paused`, the same switch order as before. Correct.
- `pushPastStop` / `PusherPauseNotice`:
  - with no rescue: `!paused` and no error posts nothing and returns nil, and a pause error posts the failure.
  - with rescue: the path is unchanged apart from field renames.
  - Correct.
- `exemptPusherFromPauseGate`: the board pusher gets a no-op restore, and the pair and prime pushers get the exemption. Correct.
- `resumeFromRunState` / `ResumeStepOf`. Cases run:
  - running with no live driver and no locks: no live driver, then the merge check, then no Go spawn (the run is running), then the refusal. Correct.
  - running with any lock: already running.
  - halted with the driver lock held and the driver waiting: the waiting answer, read only when not running, as before.
  - halted with the run lock: refused as busy; with only the driver lock: refused as busy.
  - halted with no driver strand: the Go spawn or the refusal.
  - halted with a live strand: falls through to the marker check.
  - Equivalent to the old code.
- `NoLiveDriverRefusal`, from resume.go and tented.go: `(found, retiring)` is (false,false), (true,true) or (true,false) → none, retiring or dead. `tentedResume` passes (false,false), which matches the old `DirectoryRow{}, false`. Correct.
- `runDriverSpawnAndWait` / `StartStrandFacts`, start.go:368–459. Cases run:
  - run lock held with a parked live strand: post-run work holds. Correct.
  - run lock held, no strand, no driver lock: post-run work holds. Correct.
  - must spawn: puts a driver to work, then the merge check, then the marker is removed. Correct.
  - parked live: the merge check, then the resume. Correct.
  - live strand with no marker: driver at work, then the hand-back check. Correct.
  - driver lock held alone: driver at work. Correct.
  - The new `else if parkedLive` / `else if DriverAtWork()` chain selects the same cases as the old nested `else if strandLive||driverLockHeld { if parkedLive … else … }`, because parked-live implies the strand is live.
- `parkWaiter.pauseBeforeRetry` / `ParkPause`:
  - pause 4s with 3s left: sleeps 3s, next pause 8s.
  - pause at the ceiling: stays at the ceiling.
  - past the cap (left negative): `min` gives a negative sleep, as before.
  - Unchanged.
- `reopenJudgeWindowAfterGoto` / `JudgeWindowRefusal`:
  - a non-drift target: nil.
  - `ErrRecordsDiffer`: the restore-at-halt refusal, wrapping the cause.
  - any other error: the same-goto refusal.
  - Same words, and `%w` is kept.
- `clearParkMarkAfterGoto` / `ParkClearRefusal`:
  - a Plan-Write target passes `settle=true`.
  - `state.ErrDecode`: the removal refusal naming the path.
  - any other error: the same-goto refusal.
  - The path is now computed before it is known to be needed. `PlanAheadRecordPath` is pure.
  - Correct.
- `seedAndCommitBootstrap` / `SeedChoice`:
  - unseeded: takes the kind.
  - seeded with an empty driver: keeps the empty driver, as before.
  - Correct.
  - `resolveSeedRecipe` behaves the same way.
- `bootstrapCommitPaths` / `BootstrapCommitPaths`:
  - pins stat errors: no pins path. Pins present: the pins path is appended last.
  - friction is appended before pins.
  - Same order. Correct.
- `driftwiring.replacedDecisionRecord` with `ParseRecordReplaced`: the same call. Correct.
- Test code. Each changed step checks:
  - `aheadawait`: `forkPoint` is still used (lines 293, 304); the "records commits since the call" window starts at `recordsBefore`. OK.
  - `recordsfamily_pairhub`, merged status check: one `git status --porcelain -- &lt;3 dirs&gt;` call. OK.
  - `awaitParkedGotoCases`: the lock check during the move now asserts both locks are held. Every remaining row is running. OK.
  - `recordsfamily_beam` `MarkBeamDropsTheAccountsTheBeamForkedWith`: **not OK**; see finding 1.

**Findings**

1. **MEDIUM**, design, `internal/loomcli/recordsfamily_beam_test.go:56-60`. The subtest `MarkBeamDropsTheAccountsTheBeamForkedWith` no longer checks that `MarkBeam` drops the inherited account keys.
   - The test itself now writes `max_runs: 3\n` over the beam's `beam.yaml` before `pawlDeps`/`MarkBeam` run. The account keys are therefore already gone when the `OwnAccountFile(...) == ""` and `TopLevelValue == 3` assertions run (lines 70–76).
   - A `MarkBeam` that dropped nothing would still pass. Only the commit of an uncommitted removal is exercised, at line 77.
   - The subtest's name and its comment lines 52–54 ("The first mark of a new beam keeps neither account key… the drop is committed") claim the drop.
   - Evidence: the diff piece 007 hunk at `recordsfamily_beam_test.go` @@ -54,11 +52,12 @@, and the current file at lines 50–82.

No other function or branch the diff changes gives a wrong result, swallows or misreports an error, or leaves state inconsistent on a failure path. Every refusal and notice traced keeps its words and its read order.

**Tool calls**

- Read `start.go` lines 355–470, `renderFindings` in `validate.go`, and `resume.go` lines 100–200: the diff hunks lacked the surrounding control flow (the separate `mustSpawn` branch, the read order of the resume facts) and the return shape of `renderFindings`.
- Grepped `forkPoint` in `aheadawait_integration_test.go` and read `recordsfamily_beam_test.go` lines 50–82: needed to know whether the edited await test still uses `forkPoint`, and what the beam mark subtest asserts after its setup moved.

No throwaway repository created.
