```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Behaviour → test that pins it**

- `Config.BatchWait`, minutes to a duration and a negative value read as 0: `TestConfig_BatchWait` (`internal/landingshed/config_test.go:178-195`).
- Template default `batch_wait_min: 10`: `TestLoadConfig_TemplateDefaults` (`config_test.go:121`).
- `batchWaitMinKey` classified `CategoryCrossPair`, which closes it to the local layer: none pins the category. `TestModules_EveryTemplateKeyClassified` pins only that some category is set.
- `Finalize.Call` runs `gatherBatch` between `joinQueue` and `landUnderLock`, and skips it on a front pass (`finalize.go:361-366`): **none**.
- `gatherBatch` exits early:
  - window 0: `TestGatherBatch/WindowZeroWaitsForNone`.
  - batch size 1: `TestGatherBatch/BatchOfOneWaitsForNone`.
  - nil `Runs`, nil `Queue` or nil `MemberDeps`: none.
  - own entry missing, or own entry already holding an outcome: **none**.
- Failed reads end the wait:
  - `Runs` error: `TestGatherBatch/FailedRunsReadLandsAtOnce`.
  - own `Queue.Read` error and `Queue.Entries` error: none.
- The wait reaches its deadline, with the sleep clipped to it: `TestGatherBatch/WaitsOutWindowForDueRunThatNeverJoins`, since `wantWaited` is exactly 10m.
- The wait ends once a due run joins: `TestGatherBatch/WaitsUntilDueRunJoins`.
- Poll spacing doubles 5s→30s: pinned by the same row. Sleeps of 5, 10, 20, 30, 30… first cross 5m at 5m5s; a fixed 5s poll would give exactly 5m.
- Poll spacing returns to the 5s base when the due set changes: none.
- Full batch ends the wait: `TestGatherBatch/LandsAtOnceWhenQueueHoldsFullBatch`.
- `queueHoldsFullBatch` skips dead entries through `Queue.Live`: none. The fixture's `Alive` always returns true.
- `runsDue` filters:
  - other parent: `IgnoresRunOnOtherParent`.
  - not running: `IgnoresRunThatIsNotRunning`.
  - already queued: `IgnoresRunAlreadyQueued`.
  - estimate past the deadline: `LandsAtOnceWhenEveryEstimateIsPastWindow`.
  - the caller's own slug excluded: none. No row puts the `own` run in `Runs`.
- A pause covers the run, or the pause read fails, and the wait ends (`finalize_gather.go:79-83`): **none**.
- Cancellation during the sleep: `TestGatherBatch_Cancelled`.
- A non-context `Sleep` error gives a `fail` ending: none.
- `timeToFinalize`, all branches: at Finalize, past it, no Finalize row, no rows, untimed row, spent capped at the median, partial spent: the rows of `TestTimeToFinalize`.
- `currentRow` maps an empty `Current` to the first row: `TestTimeToFinalize/FirstRowWithNoHistory`.
- `rowEnteredAt`: last visit in the current row covered by `CurrentRowCalledAgain`; last visit in another row covered by `PartWayThroughCurrentRow`.
- `rowMedians`: merging consecutive entries, leaving out the visit under way and the unstamped visit, odd and even medians: `TestRowMedians`.
- `rowVisits` takes `LastAt` over `At` for a folded entry: none.
- `rowMedians` drops a visit whose end is not after its start: none.
- `gatherRuns` and `readGatherRun` in `internal/loomcli/landinggather.go`: **none**. This covers:
  - `Slug` from `seedSlug(peer.WorktreeName)` and `ParentBranch` from the origin record.
  - `Rows` from the recipe, `Current` and `Running` from the status file.
  - skipping an absent worktree, origin record or status file.
  - leaving out an unreadable run with a Warn.
  - failing on a board read error.
- `landingDeps` fills `Gather`: `TestLandingDeps_EveryFieldPopulated` (`internal/loomcli/landingdeps_test.go:161-166`).
- `envkit.LandingDeps` fills `Gather`: `TestFullEnv_FillsEverySeam` and the battencli and loomcli `TestWire_EverySeamFilled` tables, through their `//lym:seam` lines.

No duplicated, tautological or prose-asserting test found.

**Findings**

1. MEDIUM · design · `internal/loomcli/landinggather.go:28-85`
   - Summary: `gatherRuns` and `readGatherRun` have no test.
   - What is unpinned:
     - the field mapping: `Slug` must equal the queue entry's slug, `ParentBranch` comes from the origin record, `Running` is `State == running`, `Current` and `Rows` must use the recipe's row names.
     - the left-out and skip paths.
   - A wrong slug or parent form would silently turn the wait off, or make it wait for runs that never join.
   - The change description admits the gap ("Not covered by a dedicated test: `gatherRuns`").
   - Evidence: grep for `gatherRuns|readGatherRun` in `_test.go` files returns no match; the summary's Tests section.
   - Fix: add a test that builds a hub fixture through `hubforge` with an in-flight run, its origin record and status file, and asserts the `GatherRun` fields. Include rows for a missing status file and an unreadable record.
2. MEDIUM · design · `internal/landingshed/finalize.go:361-366`
   - Summary: no test pins that `Call` runs the batch wait, or that a front pass skips it.
   - Every Finalize test runs on `envkit.LandingDeps`, whose zero `BatchWaitMin` makes `gatherBatch` return at once. Dropping the call or dropping `!front` passes every test.
   - Evidence: `envkit.go:264-271` fills `Gather` with no config wait; grep finds no `BatchWaitMin` outside the config and gather tests.
   - Fix: add a Finalize test with `BatchWaitMin &gt; 0`, a due run and a counting `Sleep`. Assert a first pass sleeps and a pass back from the fixer does not.
3. MEDIUM · design · `internal/landingshed/finalize_gather.go:79-83`
   - Summary: no test pins the pause exit, where a pause covers the run or the pause read fails.
   - Every `TestGatherBatch` row leaves `PullRequest.PauseCovered` nil.
   - Evidence: `finalize_gather_test.go:626-644`.
   - Fix: add `TestGatherBatch` rows with `PauseCovered` returning true and returning an error, each with a due run, wanting 0 waited.
4. LOW · design · `internal/landingshed/finalize_gather.go:44-50`
   - Summary: no test pins the early exits for a missing own entry or one already holding an outcome. No test pins the exit on a failed own-entry read or a failed `Entries` read.
   - Every row joins `own` with no outcome; only the `Runs` error is driven.
   - Evidence: `finalize_gather_test.go:620-624`, `:614`.
   - Fix: add rows where the own entry holds `OutcomeFailed`, where none is joined, and where the queue directory is unreadable, each wanting 0 waited.
5. LOW · design · `internal/landingshed/finalize_gather.go:100-112`
   - Summary: no test pins that `queueHoldsFullBatch` counts only live entries.
   - The fixture's `Alive` always returns true, so dropping `fz.deps.Queue.Live(entry)` passes.
   - Evidence: `finalize_gather_test.go:619`.
   - Fix: add a row whose queued entry is dead under an `Alive` keyed on PID, wanting the full wait.
6. LOW · design · `internal/landingshed/finalize_gather.go:229-243`
   - Summary: no test pins that `rowVisits` takes `LastAt` for a folded entry, or that `rowMedians` drops a visit with no positive length.
   - Evidence: `finalize_gather_test.go:545-572` builds no entry with `LastAt` or with an end at or before its start.
   - Fix: add to `TestRowMedians` a folded entry with `LastAt` later than `At`, and a zero-length visit.
7. NIT · design · `internal/landingshed/finalize_gather.go:84-89`
   - Summary: no test pins that the poll spacing returns to 5s when the due set changes, or that a non-context `Sleep` error gives a `fail` ending. No test pins that the caller's own slug is excluded from `runsDue`.
   - Evidence: `finalize_gather_test.go:605-614` keeps one due set per row and never lists `own` in `Runs`.
   - Fix: add a row where the due set changes mid-wait and assert the total wait, plus a row listing an `own` run that would be due.

**Tool calls**

1. A grep of the `_test.go` files under `internal` and `cmd` for `gatherRuns`, `readGatherRun`, `BatchWaitMin`, `gatherBatch` and `GatherDeps{`. My context had the diff's tests but not the existing tests that might drive these paths.
