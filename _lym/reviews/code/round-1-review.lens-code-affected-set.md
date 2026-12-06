```yaml
lens: code-affected-set
outcome: reported
```

**Affected set, per change:**

- **`statusRunView` and the move of `lastRepeats`/`newestEntryAt` to `runviewstatus.go`.** Callers are `dobbyreads.go:392` and `dobbynotice.go:129` (`lastRepeats`), both in the same package, so the move breaks nothing. The tests are `TestStatusRunView` and the remaining `DobbyRuns` rows. Covered.
- **The `dobbyruns_integration_test.go` header.** It drops "pause hold". `DobbyRuns` still reads the pause record (`dobbyreads.go:373`), and the header no longer claims it pins that. The header is consistent with what the test now asserts. Covered (whether the coverage loss matters belongs to the tests lens and the handler).
- **The `TestHubCatchUp` / `TestHubCatchUpReads` split.** The file header was updated. `catchuppush_integration_test.go:2` ("No test here calls t.Parallel") is still true. Covered.
- **The `TestCancelCmd_RemoveRefusesFromInsideTheBeam` merge.** Nothing references the old name. Covered.
- **`copyHub`, `copyRegistered` and `stampRunningBuild` write the hubreconcile build stamp by hand.** The rule document is `pattern/PATTERN-test-stand-ins.md`, and the diff does not follow it. The duplicate hand-written stamp in `lifecycle_integration_test.go` (~line 254) was left as it was. See findings 1 and 3.
- **`alphaBetaHub` as the only serial-phase template.** The claim appears in the `hubtemplates_integration_test.go` comment, the `teardownpush_integration_test.go` comment and commit `3f2519be7`. It is false. See finding 2.
- **The `noticeHub` shortname is now written after the pairs.** Pair add (`fabricengine` add, `hubforge` pair) does not read the shortname. Covered.
- **Commit trailers.** The range has no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, so none needed judging.
- **Declared PATTERN changes.** None are declared. Covered.

**Findings:**

1. **BLOCKING, design.** `internal/battencli/hubtemplates_integration_test.go:124-138`.
   - `stampRunningBuild` hand-writes hubreconcile's stamp record, `{"build_key": …}`, at `hubreconcile.Geometry.StampPath()`.
   - PATTERN-test-stand-ins says "a record of another module is written by that module's own writer… the test edits no byte" and "no change adds a stand-in this rule forbids". hubreconcile's writer is the unexported `writeStamp` (`internal/hubreconcile/stamp.go:59`). The record's only exported producer path is `hubreconcile.Ensure`/`EnsureOrWarn` (`hubreconcile.go:57,67`).
   - The helper adds a package-wide stand-in that every `copyHub`/`copyRegistered` call uses.
   - Fix: produce the stamp through the real module, for example `hubreconcile.Ensure` on the copy (or on the template at build time, if hubforge's rules allow it), or move the stamping into the module that owns the record.
2. **LOW, consistency.** `internal/battencli/hubtemplates_integration_test.go:146-147` (the `alphaBetaHub` comment), `internal/battencli/teardownpush_integration_test.go:642` ("so the serial phase builds no other"), and commit `3f2519be7`'s subject ("the serial tests build one hub template").
   - Serial top-level tests also copy the `Shape{Anchor: "."}` template, so a second template is built in the serial phase:
     - `TestHubCatchUp`'s subtest `A_pair_directory_with_no_worktree_registration…` (`catchup_integration_test.go`, `copyHub(t, hubforge.Shape{Anchor: "."})`);
     - `TestBattenIntegration_CommandRowsIgnoreACommandSetInTheTasksTrackedLayer` (`lifecycle_integration_test.go:436`);
     - `TestBattenIntegration_RunReconciles…` (`lifecycle_integration_test.go:252`);
     - the `Setenv` tests in `accountpick_integration_test.go:127,232`.
   - `hubforge` builds templates on first use, once per binary (`internal/hubforge/template.go:62-65`).
   - The comments and the commit claim are false. Fix: correct the comments, or move those serial tests onto `alphaBetaHub`.
3. **NIT, consistency.** `internal/battencli/lifecycle_integration_test.go:~254`.
   - `TestBattenIntegration_RunReconcilesTheHubBeforeAndThePairAfterCreating` still builds the running-build stamp inline, with the same `json.Marshal` of `build_key` and the same `StampPath` write. That duplicates the new `stampRunningBuild` helper.
   - This disappears with whatever fix finding 1 takes. Otherwise it should call the shared helper.

No throwaway repositories were created.

Tool calls:
1. grep for references to the removed test, the moved helpers and the old header phrases; for shortname use in pair add; and for trailers in the range log. My context lacked callers outside the diff, such as `dobbynotice.go`, and the trailer check.
