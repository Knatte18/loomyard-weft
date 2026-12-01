```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, the test row that would fail if it broke.

**Per behaviour, the test that pins it:**
1. A run at the last review row is not waited for, whatever its estimate: `TestGatherBatch/IgnoresRunAtLastReviewRowDueWithinWindow`.
2. A run past the last review row is still waited for: `TestGatherBatch/WaitsUntilDueRunJoins` and its sibling rows (`atDescribe` with `LastReviewRow: "Review"`).
3. A run whose recipe has no review row (empty `LastReviewRow`) is waited for at every row: **none**.
4. `loomrecipe.LastReviewRow` for darn, tapestry (inside its Jacquard block), hardener, pawl, and an unknown recipe: `TestLastReviewRow`.
5. `readGatherRun` carries `LastReviewRow` from the recipe: `TestGatherRuns` (`LastReviewRow: "Code-Burler-Fix"`).
6. A batch wait that lasted becomes one `landing_batch` wait in the record, with the right bounds: `TestGatherBatch` record assertions on rows with a nonzero `wantWaited`.
7. A batch wait that did not wait leaves no record: `TestGatherBatch` rows with `wantWaited == 0`. These hold only on the frozen fake clock; see finding 4.
8. `recordWait` skips an empty `RecordsDir` and a zero-length wait, and logs a failed write: none for the empty directory or the failed write. This is minor.
9. The parent guard reports stretches as `parent_lock`, then `lock_queue`, then `parent_lock`, each starting where the last ended: `TestParentGuard_EnsureTakesFreeLockAndWaitsBehindAnother`, the "tells each stretch" subtest.
10. The guard's last stretch on a paused, cancelled or failed acquire still goes to `onWaitEnd`: **none**.
11. `landingwait.Append` keeps order, creates the file and its directory, and keeps unknown keys: `TestAppend`.
12. `landingwait.Parse` tolerates an unknown key and refuses input that is not JSON: `TestParse`.
13. A landed run's record is counted per kind and out of active time, and lands in the bucket waits: the `TestComputeTiming` row "a run's landing wait record counts each landing wait under its own kind…".
14. A wait of unknown kind in the report is a finding: the same row (`kind "unheard_of"`).
15. A landing wait record that does not decode is a report finding: **none**.
16. A pair records branch (finished or in flight) has its landing wait record read at the branch tip (`timing.go:334`): **none**.
17. A done pair branch, live or not, is `finished`: it ends at Friction-Reflect and enters no median: the `TestComputeTiming` row "a pair branch whose shed state is done is finished…".
18. A non-live branch that is not done is still left out as abandoned: the existing abandoned row (`timing_test.go:1019–1025`).
19. `RunStateFinished` in `timeRun`: pinned by the row in item 17.

**Findings:**

1. **MEDIUM**, design — `internal/reportengine/timing.go:334` (`selectPairRuns` → `readLandingWaits` at the branch tip). No test gives a pair branch, finished or in flight, a landing wait record. Deleting that call would pass every test, yet the board entry wants waits read "at the archive tag or branch tip". Evidence: `timing_test.go:935–944` puts the record only on a landed run (`landedRunWith`), and the finished-run row at `timing_test.go:1190–1191` passes `nil` for extra files.

2. **LOW**, design — `internal/landingshed/finalize_gather.go:159–161` (`pastLastReview` with an empty `LastReviewRow`). No `TestGatherBatch` row has a running candidate with an empty `LastReviewRow`. The doc comment's "A run whose recipe has no review row is past it at every row", which is how pawl runs keep being waited for, is unpinned. Evidence: every running fixture at `finalize_gather_test.go:150–157` sets `LastReviewRow: "Review"`, and `timing` (line 145) is not running.

3. **LOW**, design — `internal/reportengine/timingwaits.go:342–345` (`readLandingWaits` decode failure). No report test feeds a record that does not decode, so the "a record that does not decode is a finding" branch the reportengine doc states is uncovered. Evidence: `TestParse/NotJSONIsAnError` (`record_test.go:705`) covers only the parser. No `TestComputeTiming` row writes a malformed `landing-waits.json` (grep shows only the row at line 935).

4. **LOW**, design — `internal/landingshed/finalize_gather_test.go:270–276` (the "no record" assertion). The assertion that a wait which did not wait leaves no record passes only because the fake `gather.Now` stands still between `start` and the deferred `recordWait`. In production `Now` is `time.Now` (`landingdeps.go:392`), so the run leaves a record of a few milliseconds. The test name and doc comment claim behaviour the production clock does not have; the correctness side of this belongs to the code-correctness lens. Evidence: `finalize_gather.go:51` (`defer … recordWait(KindBatch, start, gather.Now())`) and `finalize.go:854` (the guard is only `!to.After(from)`).

5. **LOW**, design — `internal/landingshed/parentguard.go:101` (`endStretch(ended)` on a paused, cancelled or failed acquire). No test checks the stretch reported when the wait ends without the lock. Evidence: the only `onWaitEnd` test is the granted-path subtest at `parentguard_test.go:455–507`.

Tool calls:
- Read `finalize_gather_test.go` lines 136–200 and grepped the test files for `LastReviewRow`, `landingwait` and `abandoned`. The manifest held only the diff hunks, not the test's fixtures and row table, nor which report tests write landing wait records.
