# Engine tests: remaining broad flows, gate table, trace2 dirs, the cut

`internal/fabricengine`'s tests are now a small set of broad tier1 tests over real hubs, one per action kind family and flow shape, plus the builder-call cap and its counter's self-test.
Each broad test drives the exported API and asserts through refs, files, engine-exported errors and `internal/fabriclayout` mutation kinds.
The same tests can then run unchanged against a later restructuring of the engine and measure both sides of it.
No engine production code changes.

| Figure | Before (`762fdbfba`) | After |
|---|---|---|
| `func Test` count in the engine's test files, `TestMain` included | 466 | 19 |
| `builderCallCap` | 1975 | 63 |

## What changes

- **Per-call trace2 directories.**
  The rig's `traced` and `tracedErr` wrap every verb call a broad test makes.
  When `FABRICENGINE_TRACE2_ROOT` holds an absolute directory, `traced` points `GIT_TRACE2_EVENT` at `<root>/<test name>/<call number>-<verb>` for that call alone and sets `GIT_TRACE2_ENV_VARS` to `LYM_FIXTURE_GIT`.
  A detached child the call starts inherits the setting.
  Fixture git processes can be told apart and left out.
  When the variable is unset, `traced` only makes the call.
  A counting run must run the tests one at a time, with `-parallel 1`, because the variables are process-wide.
  The rig's header documents the switch.
- **New broad tests:**
  - `broadsync_test.go`:
    - `TestPull_FastForwardsBothSidesAndHandlesARewrittenOrigin`: a pair fast-forwards, then a rewound code branch is refused with `ErrWarpRewound`.
      On the prime, a rewritten origin is re-anchored, then refused with `ErrWarpDivergedUnpushed` over unpushed work.
    - `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`: one success row, then one row per rejection class (not fast-forward on either side, declined, transport, rewound, deferred).
      Each failure row asserts the `PushFailedError` class, the failed-push record and the owed state.
    - `TestCommit_CommitsOnlyTheNamedPathsAndRecordsEachCommit`: `Commit` and `CommitAnchoredPaths` commit only the named paths, commit nothing when there is nothing to commit, and refuse a secret-looking path.
  - `broadreconcile_test.go`:
    - `TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin`: `Reconcile` repairs a removed records worktree, a missing or stale junction and a vanished pair.
      `ReconcileOrigin` judges a pair origin moved and one whose branches origin dropped, then moves only the first.
    - `TestCloneHub_BuildsAHubFromItsOriginAndReplacesAStandingOne`: a fresh clone, a clone adopting origin's records branch and anchor, and a refused clone over a standing hub.
      It also covers a reset refused over work origin lacks and a reset that accepts the loss.
  - `broadmerge_test.go`:
    - `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver`: the landing merge and its landing push, conflict refusal and recovery, and `HandOverTips`.
    - `TestTakeOverRun_MovesARunToThisMachineOrRefusesWithNothingMoved`: success, and the `ErrPairPushRunning` and `ErrAnchorChange` refusals.
  - `broadguards_test.go`:
    - `TestDestructionGate_RefusesOrActsPerCheck`: one table through the exported verbs that destroy, with rows for a containment refusal, an ownership refusal, a dirtiness refusal, and force passing dirtiness but never ownership.
    - `TestRequiredSeams_RefuseAVerbBeforeItActs`: replaces the narrow test of the same behaviour.
- **Cut.**
  Every other engine test file is deleted.
  The helpers the broad tests share move into `broadrig_test.go`.
  `export_test.go` keeps only the names the broad tests read.
  `TestMain` drops the teardown stand-in that only a deleted test spawned.
  `builderCallCap` is set to the total the remaining files make.
- **Docs and guards.**
  The engine's package doc describes the broad-test layout, and so does `docs/overview.md`'s test section.
  `cmd/lym/cwdmutation_test.go` drops its subject entry and watch path for the deleted `coalesce_integration_test.go`.
  A sandbox doc no longer points at a deleted test helper.

## Design decisions

- The destruction gate's four checks are taken as containment, ownership and dirtiness refusals, plus force passing dirtiness alone.
  The request-shape check can only fail on a programming error, so no exported verb reaches it.
  `Remove` refuses an unforced dirty pair with its own dirty check before the gate runs, so the dirtiness refusal row goes through `ResetPairCode`.
  The `Remove` rows pin the unforced refusal and the forced removal.
- `Prune` and `Cleanup` report protected entries in their results instead of returning gate refusals.
  Their cases stay in `TestPruneAndCleanup_RemoveAStalePairThenArchiveItsOrphanBranch`.
- `TestRequiredSeams_RefuseAVerbBeforeItActs` unsets process-wide seams, so it is not parallel.
  Go runs every non-parallel top-level test before releasing the parallel ones, so no other test sees the unset seams.
- The trace2 variables are set with `os.Setenv` for the length of one call, not with `t.Setenv`, which a parallel test may not call.
  They are restored as soon as the call returns, so git run by the setup steps between calls is never written to a call's directory.

## To check by hand

- **The new tests have not been run.**
  The broad tests in `broadsync_test.go`, `broadreconcile_test.go`, `broadmerge_test.go` and `broadguards_test.go` compile under `go vet` but were not run for this description.
  Some of their assertions rest on behaviour read from the code rather than observed.
  Examples are the exact mutation targets a reconcile repair records, and the owner tag a takeover writes when the worktree holds scratch files.
- **The builder-call total.**
  `builderCallCap` is 63, counted from the remaining files' `hubforge` and `gitkit` calls.
  `TestEngineTests_StayWithinTheBuilderCallCap` confirms the total is not above it.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
