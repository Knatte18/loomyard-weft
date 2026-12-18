```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs, including empty, nil and failure cases.

**Per function or branch: the case I ran and the verdict**

- **`dependencyAwaitDeps` stuck count** (`aheadwiring.go:54-65` → `loomcore.StuckCount`): an empty history gives 0. History `[{row, stuck, repeats 2}, {other row, stuck}, {row, not stuck, repeats 3}]` gives 3, which matches the old loop. The status read error is still returned first. Correct.
- **`LandingsOf`**: wanted slugs `["a", "missing"]` give `{a: commits, missing: nil}`, the same as the old loop. With nil slugs it returns an empty map. Correct.
- **`recordAheadAlignEntries` → `VerbRefusalText`**: if the verb exits 0, it returns `""`. For output `{"error":"x"}` it returns `x`. For non-JSON output, or JSON with an empty error field, it returns the output trimmed. `out.String()` holds the same bytes as `out.Bytes()`. Correct.
- **`writeThroughDeferredPush` → `RetriesDeferredWrite`**:
  - Attempts 1 to 3 deferred: it sleeps and retries.
  - Attempt 4 (`aheadOfPushAttempts`) deferred: it returns the error.
  - A nil or other error on attempt 1: it returns at once.
  - The new condition `!(deferred && attempt < n)` equals the old `attempt == n || !deferred` for every attempt from 1 to n. Correct.
- **`aheadDependencies` → `StandDependencies`**: `dependsOn [a, b]`, pending `[a]` gives b landed and a going on to `countsAsPlanned`, in the same order as before. With empty `dependsOn` the result is empty. Correct.
- **`countsAsPlanned` → `PlannedCandidate`**: a note, a task with `ahead_of`, and a task with a nil status (`RunStatusProducer` returns `"", false`) each return false, nil. `RunStatusProducer` (`boardengine/runlock.go:42`) is a pure string cut, so calling it before the kind check makes no read earlier. Correct.
- **`aheadSnapshot` → `TopLevelPlanFiles`**: files `plan/a.md`, `plan/x/b.md`, `plans/c.md` and `plan` give only `a.md`. Nil files give an empty, non-nil map, as before. Correct.
- **`landingDeps` `TaskHead`, `FirstParent`, `TaskRemoteTip` and the `IsAncestor` call**: the ref strings are byte-identical: `refs/heads/<b>`, `<c>^1`, `refs/remotes/origin/<b>`. Correct.
- **`UpstreamLacks`**:
  - `ErrNoUpstream` gives Absent → true, nil.
  - `ErrRefNotFound` gives Pruned → false, nil.
  - Another error gives Present, then `err != nil` → false, err.
  - Success with an `IsAncestor` error gives `CommitLacksUpstream(Present, false)` → true, err, the same as the old `!onUpstream, err`.
  - `IsAncestor` is still reached only for a present upstream.
  
  Correct.
- **`beamLandingRecordSeams` drop subject** and **`commitRunStatus`**: the subject is identical. Kept with no file gives `[status]`; kept with a file gives `[status, kept]`. Correct.
- **`pullRequestRecordCommitter`** (`landingdeps.go:615-643`):
  - The subject now uses `slug`, which is `seedSlug(l.WorktreeName)` (`landingdeps.go:598`), so it is unchanged.
  - Commit stopped by the guard (`guardedCommit` returns false, err wrapping `errPushStopped`, `prepush.go:344`): Stopped → nil.
  - Commit error: Failed → err.
  - Committed false: Unchanged → nil.
  - Committed and tented: StaysLocal → nil.
  - Otherwise it pushes:
    - push stopped → nil;
    - push owed → nil;
    - push succeeded → nil;
    - other push error → err.
  - One edge: committed true together with an error (the commit made, then the sync failed). `tented()` is now evaluated before the switch, but its result is ignored because Failed comes first, and the error is still returned.
  
  Correct.
- **`rowEntry` → `RowEntryIndex`**: nil history gives 0. `[W, F, F]` gives 1, `[F, D, F]` gives 2 and `[F, F]` gives 0. Correct.
- **`parentLockDeps.PauseRequested`**:
  - A read error gives false, err.
  - Not found gives false, nil.
  - `pause_after` naming the current producer gives true.
  - `pause_requested` alone gives false.
  
  Correct.
- **`holdsParentLock`**:
  - The first error is logged and returns false, with `lastError` set to it.
  - The same error again is not logged and returns false.
  - A different error is logged.
  - A success clears `lastError` and returns `held`.
  - An error whose text is empty is not logged, exactly as before.
  
  Correct.
- **`loopLockOwner` → `HoldsLockAsLoop`**: `ReadLoopPIDRecord` returns a value `LoopPIDRecord` (`shedverbs/looppid.go:47`), so `rec.LoopID` on an error is a zero-value read and cannot be a nil dereference. Each case takes the calling process:
  - a read error (logged as before);
  - not found;
  - the teardown ID;
  - a dead loop.
  
  Only a live loop is taken as the loop, and `ProcessAlive` is still called lazily. Correct.
- **`commitRunStatus`, `failingTestsOf` → `FailedTests`**:
  - An empty log gives nil.
  - A package failure is left out.
  - A test `p/a.TestA/Sub` gives `{p/a, TestA/Sub}`.
  - An ID without the prefix is kept whole.
  
  This is the same as before. Correct.
- **`landingDobbyWorktree`**:
  - A `RootDriven` error gives (slug, err).
  - Not root-driven gives slug.
  - Root-driven with a `DriverOf` error gives (`""`, err), as before.
  - Root-driven with driver `d` gives `d`.
  - Root-driven with no driver gives the prime's name.
  
  Correct.
- **`landingDobbyStartCommand`**: an error gives `lym beam start <slug>`. The prime's worktree gives `lym beam start root`; any other gives `lym beam start <w>`. Correct.
- **`pawlDeps` start command**: when the prime does not resolve, it gives `lym beam start <slug>`. Correct.
- **`pawlRecheck` → `LandRecheckLines`**:
  - A refusal together with blockers gives only the refusal's ways forward, as in the old switch.
  - A nil refusal with blockers gives the work-remains line.
  - An empty owner gives `OwnedElsewhere` false.
  - The line order is the same: refusal or work, beam, parent, ready.
  - The words are identical.
  
  Correct.
- **`surfaceBeamUpWarnings` → `BeamUpWarningLine`**: nil warnings give `""`, which returns early. Correct.
- **`dropForkedAccounts` subject**: identical. Correct.
- **`statusCommitPathspec` → `StatusCommitPathspec`**:
  - With nothing present: `[status]`.
  - With everything present, the order is status, reviews, durable, driver records, settle, stop, usage, kept, pull request. This matches the old append order.
  - Every stat and `HoldsFile` was already made unconditionally before.
  
  Correct.
- **`planCommitPathspecWith` → `StagesImplementerDirectory`**:
  - A directory holding a file is kept and `tracked` is not asked.
  - An empty directory: tracked true gives kept, tracked false gives dropped, and a tracked error gives kept, as before.
  - The closure is called synchronously, so the loop variable it captures is safe.
  
  Correct.
- **`amendmentPathspec` → `StagesAmendmentRecord`**:
  - An existing record is kept and `tracked` is not asked.
  - An absent record: tracked true gives kept, tracked false gives nil, and a tracked error gives nil, as before.
  - A stat error other than "not exist" (for example, permission denied) counts as absent, which is also unchanged.
  
  Correct.
- **`finishesAsSketch`**: all four combinations of Finalize and Raddle-File match `!a && !b`. Correct.
- **`sketchFinish` notice**: it is reached only when `errors.Is(refusal, ErrSketchRefused)` (`wiring.go:260`), so `refusal` is never nil and `refusal.Error()` cannot panic. The text equals the old `%v`. Correct.
- **Commit subjects** (discussion, description, carry-over, webster, plan, parts, parts-plan, status, pull request record, re-align): every noun in `runCommitNouns` is byte-identical to the old literal. Correct.
- **`NotifyParent` → `ParentNoticeLine`**: identical text. Correct.
- **`segmentBounces` → `ClassifyStatusRead`**:
  - A "not exist" error → absent → (0, 0, false, nil).
  - Any other error → failed → err.
  - No error and not found → absent.
  - Found → it goes on.
  
  Correct.
- **`copyHubTemplate`**: it copies and then registers the cleanup, in the same order as the fixtures that called both before. Correct.
- **`waitForFixtureProcessesToExit`**: the first poll runs at once and later polls wait on the ticker. The deadline and kill logic are unchanged, and the ticker is stopped when the cleanup returns. Correct.
- **New tier0 rows** (`TestJoinQueue`, `TestLandPrefix`, `TestGateChainCommit`, the GitHub owed-push row, `TestSettleParent_LandingCases`, `TestHasParentWork`, `TestClearRecordedGap`, and the loomcore tables): I read each row's inputs against the expected outputs. None asserts a value that contradicts the code in context. Whether they pass is the gate's to report.

**Findings:** none. Every changed function keeps its inputs, branch order, error returns and lazy reads. Refusal and notice words are unchanged.

**Tool calls:** 1 (I created no throwaway repository).
- I read `sketchFinish`'s refusal guard (`wiring.go:259-267`), the body of `pullRequestRecordCommitter` after line 612, and `prePushCheck.guardedCommit` (`prepush.go:344`). My context did not show whether `refusal` can be nil before `.Error()`, what `slug` and the switch's tail are, or what a stopped commit returns.
