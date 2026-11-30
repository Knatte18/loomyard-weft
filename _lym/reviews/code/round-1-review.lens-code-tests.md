```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that pins it.

**Behaviour → pinning test**

- Ahead-Check with every dependency landed, plus the removal of a verdict-holding record and the clearing of the mark: `TestAheadCheck_Call` "a verdict record is removed with the mark…" (internal/loomshed/aheadcheck_test.go:605).
- The wait verdict with no session when a dependency no longer counts as planned: `TestAheadCheck_Call` "a dependency that no longer counts as planned…" (aheadcheck_test.go:625).
- The Stuck on an unreadable tip, with its way forward: aheadcheck_test.go:642.
- The yield on an unapproved snapshot plan, the kept first-yield record, and the wait verdict once the wait has passed: aheadcheck_test.go:659.
- The session verdict recorded with the tips, and the snapshot files written: aheadcheck_test.go:691.
- A session that ends not Done passes its outcome through: aheadcheck_test.go:717.
- The tolerant rewrite of the plan-ahead record: `TestUpdatePlanAhead_KeepsAnUnknownKey`.
- `ParseAheadVerdict`'s accepted shape and refusals: `TestParseAheadVerdict`.
- **`NewAheadVerdictGate`** (passes on a valid file, findings on a missing or invalid file, error on a listing fault): **none**.
- **`writeSnapshot`'s "absent plan" and "plan does not parse" cases, both counted as unapproved**: **none**. Only an approved and a valid-unapproved plan are driven.
- The `aheadCheckEntry` refusals and its build: `TestAheadCheckEntry`.
- The `aheadCheckModel` and `aheadSnapshotWait` defaults and refusals: `TestAheadCheckSettings`. The `float64` and `int64` branches of `aheadSnapshotWait` have no row; minor.
- **`AheadCheckTable`'s values and seat**: no direct row. The shuttleparity seat catalog builds it and markers_test pins the stencil's markers.
- `LoadTapestryConfig`'s `plan_ahead` defaults and refusals, and `FullKeyName` for `plan_ahead`: tapestry_test.go (the default row and the two refusal rows).
- `PastPlanApproval`: `TestPastPlanApproval`. It has no Code-Review ring row, Code-Burler-Review or Code-Burler-Fix.
- `aheadDependencies` landed/planned and the Plan-Write unplan: `TestAheadCheckDeps_OverRealHub` subtest 1.
- **`countsAsPlanned` refusing a dependency that carries `ahead_of`, a non-task kind, or a non-run status; `aheadDependencies` returning nil for a run with no board entry**: **none**.
- `aheadSnapshot` reading the record and plan files, and the unreadable case: `TestAheadCheckDeps_OverRealHub` subtest 2.
- **`aheadSnapshot`'s filter that drops nested plan files**: **none**. The fixture plan holds no nested file.
- `PairRecordsSnapshot` local tip, origin tip and absent pair: the `TestSlugRecordsTags` subtest (recordsreads_integration_test.go:181).
- **`PairRecordsSnapshot`'s fetch-by-SHA when the origin tip is missing locally**: **none**. The test deletes only the branch, so the commit stays present and `SHAExists` is true. The same holds for the broken-worktree and no-origin errors.
- `SetAheadOf` sort/dedup, clear, unchanged-writes-nothing and refusals: `TestSetAheadOf`, with git skipped only.
- **`writePushed`'s git path (pull, commit, push) for `SetAheadOf`, and the no-change return on that path**: **none** in boardengine. The loomcli tier1 subtest 3 drives `SetAheadOf` over a forged hub but asserts only the field, not the commit or push.
- Clearing on a non-run status through `SetStatus` (nil, done) and an upsert of null; keeping it on another run status and other upserts; refusing it in an upsert payload: `TestAheadOfFollowsRunStatus`.
- Replay of a local `ahead_of` set, and `scopeChanged` ignoring `AheadOf` under a run lock: replay_test row `ACommitThatSetsOnlyAheadOfLandsOnAMovedOrigin`.
- **`Rename` rewriting `ahead_of`, and `RemoveTask` and `Prune` stripping a removed slug from `ahead_of`**: **none**.
- **`withoutRunFields` clearing `ahead_of` on a Sketch**: **none**.
- Render of the At cell and meta line: `TestRender_AheadOfMark`.
- Recipe row placement, entry numbers, progress, shape and timing phase: blockrecipes_test, recipe_test `TestEntryNumbers`, progress_test, shape_test and the existing reportengine phase tests.
- The interrupt policy: covered only by the closed-vocabulary test. Acceptable.
- The batten stage renumbering: overview_test rows updated.

**Findings**

1. MEDIUM · design · internal/boardengine/store.go:801, store.go:1065, rename.go:105, sketch.go:59. Four writer behaviours the diff adds have no test row, and D9's "every other board writer carries the field" rests on them:
   - `RemoveTask` and `Prune` strip a removed slug from `ahead_of`;
   - `renameSlug` rewrites `ahead_of`;
   - `withoutRunFields` clears `ahead_of` on a Sketch.
   Evidence: in the diff, only board_test.go, render_test.go and replay_test.go in boardengine touch `AheadOf` (grep of `*_test.go` for `AheadOf|ahead_of`).
2. MEDIUM · design · internal/loomshed/aheadcheck.go:176. `NewAheadVerdictGate` has no test. Its three outcomes are untested: a missing file gives findings, an invalid file gives findings, a valid file passes. A broken gate would hand off an unparseable verdict, and `Call` would then fail with an error. Evidence: aheadcheck_test.go never references `NewAheadVerdictGate`, and entries_aheadcheck_test.go only builds the entry.
3. LOW · design · internal/loomshed/aheadcheck.go:408–414. No row drives `writeSnapshot` with an empty plan or a plan that fails to parse. Both are counted as unapproved and lead to the yield. Evidence: aheadcheck_test.go:663/695/721 feed only `aheadPlan(true|false)`.
4. LOW · design · internal/loomcli/aheadwiring.go:1407–1415. The `countsAsPlanned` branches with no row: a dependency carrying `ahead_of`, a non-task kind, and a status that is not a run status. Each gives not-planned. Evidence: aheadwiring_integration_test.go:1550–1568 drives only Webster and Plan-Write.
5. LOW · design · internal/fabricengine/recordsreads.go:1774–1778. `PairRecordsSnapshot`'s fetch by SHA is never reached. The test deletes the local branch but the tip commit stays in the object store, so `SHAExists` is true. Evidence: recordsreads_integration_test.go:1845–1854.
6. LOW · design · internal/boardengine/board.go:33–48. The git path of `SetAheadOf` has no boardengine row, neither commit-and-push nor the unchanged no-op. `TestSetAheadOf` runs only with `SkipGit: true` (board_test.go:181). Evidence: board_test.go `TestSetAheadOf` uses `newAheadBoard` → `newTestBoard`.

Tool calls:
1. I grepped the `_test.go` files for `AheadOf`/`ahead_of`, `newTestBoard` and the interrupt-policy tests. My context did not show which test files outside the diff touch the field, whether the board test fixture skips git, or how the interrupt policies are tested.
