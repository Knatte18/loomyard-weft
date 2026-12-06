```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes through one concrete case.

**Functions and branches, with the case run**

- **`statusRunView`** (`runviewstatus.go:18`), all four cases correct:
  - Status with history `[Seed-Child done, Run-Shed stuck repeats 2 last_at 08:30]`, plus a live pause entry on "subject" (09:00, reason set) and a resumed entry (06:00–07:00, reason set). Result: HistoryLen 2, LastRepeats 2, Error copied, Covered true, PausedSince 09:00, PauseHold true, HoldLiftedAt 07:00, StoppedAt 08:30, Held false (the caller is not `BoltHoldCaller`). This matches `pauserecord/record.go:240-264`.
  - Empty history and empty record: every coverage field is zero, LastRepeats 0 and StoppedAt zero.
  - `"refusal":"pause"`: PauseRefusal true. No refusal: PauseRefusal false.
  - Field for field, the struct matches the inline literal it replaces (diff part 1, old lines 388–404). `NoSlot` and `EntryEnded` are still set at `dobbyreads.go:393`.
- **`lastRepeats`** and **`newestEntryAt`** (`runviewstatus.go:36,46`) moved unchanged and are correct.
  - Empty history gives 0 and the zero time.
  - `last_at` absent falls back to `at`.
  - `"yesterday"` fails to parse and gives the zero time.
- **`dobbyRunViews` call site** (`dobbyreads.go:392`), correct.
  - `pauserecord.Read` still fails the read before the loop, and `now` is still `time.Now()`.
  - No view field is lost or set in a different order: `PastLand`, `Run` and `NoSlot` are still set after the helper call.
- **`stampRunningBuild`** (`hubtemplates_integration_test.go:124`), correct.
  - The JSON `{"build_key": K}` with K = `BuildKey(Running(), Fingerprint())` decodes into `stamp` (`stamp.go:21`).
  - `readCurrentStamp` (`walk.go:113`) compares only `BuildKey`, so the hub reads as current.
  - The missing `Identity` fields are used only for the log.
  - The stamp still reads stale when a repo default is absent (`hubreconcile.go:50-56`), so the reconcile is not skipped on a hub that lacks its defaults.
- **`copyHub`** and **`copyRegistered`**: correct. Each copy gets its own stamp in its own temp directory, because `CopyRegistered` copies the template (`hubforge/template.go:441`).
- **`pairBranch`** (`hubtemplates_integration_test.go:179`): correct.
  - At every call site it is read before the test detaches HEAD, deletes the pair or corrupts objects: `catchup_integration_test.go:201/214/235/246/267` and `readopt_integration_test.go:329/355`.
  - It is also read before the push fixture (`catchuppush_integration_test.go:361`).
- **`TestHubSlots_LeavesOutARunThatHoldsNoSlot` rows** (`hubslots_test.go`), run through `HubSlots` (`dobbyreads.go:138-205`). All seven reach `continue` at the intended branch:
  - Own run: dobby "" and known parent "". The keep check `parent != ""` is false, so `battenRunsWhere` drops the run.
  - Entry done and entry gone (`entries:[]`, so `onBoard` is false): both go through `entryEnded`.
  - Pawl: `runTakesNoSlot`.
  - Done run: `lockHeld` returns false over an unheld lock in the temp run directory (`dobbyreads.go:545`).
  - Cancelled run: the cancelled state check.
  - Owned elsewhere: `OwnedElsewhere`, given the members key.
  - A run that is not left out would reach `parkedHoldsNoSlot`, so a broken leave-out would count the run and give OtherRuns 1. The rows can therefore tell a working leave-out from a broken one, provided the run is listed.
  - The board and beam.yaml writes give `LoadConfig` and `ReadTasks` valid input (`startguard_test.go:471`).
- **`TestHubSlots` integration rows**: correct. The remaining six rows now always use dobby "a-beam". Every one of them used "a-beam" before the change too, so no row's case changed.
- **`TestHubCatchUpReads` subtests with `t.Parallel`**: correct.
  - Each subtest copies or builds its own hub.
  - The rename to `h.Path+"-unread"` and its restore through `t.Cleanup` touch only that test's temp hub.
  - `HubCatchUp(...).Launcher` builds the deps without calling `Register` (`catchup.go:246-258`).
- **`CancelRemoveOfTheBeamFromInsideItNamesThePrime` subtest** (`beamguard_integration_test.go:215`): correct. It runs `cancel b --remove` from `beamCwd`, the same cwd and arguments as the old `ExecuteIn`, over the same `beamTemplate` hub. A refusal writes nothing, so the subtests after it are unaffected.
- **Slug changes**:
  - `readopt` subtests now use `TemplatePairSlug`, and the slug-literal assertion was updated to `%q` of the same constant (`readopt_integration_test.go:398-401`).
  - `TestWiredStartPusher` changed `task1` to `alpha` and its expected `"alpha/alpha"` with it (`teardownpush_integration_test.go:652`).
  - `HubRunSlugs` changed `under-*` to `m` and `p`, which keeps the same parent shape: `p` comes from the prime and `m` from beam `b`.
  - `noticeHub`'s shortname is now written after the pairs exist.
  - All of these are consistent.

**Findings**

None. No branch I ran returns a wrong result, swallows an error or leaves state inconsistent on a failure path.

**Tool calls**

1. `dobbyreads.go:366-410` and `pauserecord` `Coverage`/`CoverageOf`: to confirm the call site keeps every field and to run the pause rows; my context lacked both.
2. `writeBoardHub`, `lockHeld` and `ParseStatusTolerant`: what the tier0 `HubSlots` rig writes, and how the done-run lock read behaves over a temp directory; not in my context.
3. `hubreconcile` `stamp.go`, `Ensure` and `readCurrentStamp`: whether a hand-written stamp holding only `build_key` reads as current; my context had only the function names.

I created no throwaway repositories.
