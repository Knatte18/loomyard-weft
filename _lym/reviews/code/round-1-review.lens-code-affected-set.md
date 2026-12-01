```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set lens. For each signature, message, behaviour or test the diff changes, I checked what else reads or describes it and whether the diff left any of it wrong.

**Per change, the set found and whether it is covered**

- **Engine symbols removed** (`trailerValue`, `matchParentBranch`, `stageablePaths`, `remoteDivergenceWayForward`, `moveUnderAnchor`, `reachedByAny`, `branchCommit`, `MatchParentBranchForTest`, `TreeAnchorForTest`): no Go, `.md` or `.yaml` reference survives outside `docs/research` and `docs/benchmarks/test-redundancy.md`. The redundancy report is a measurement report and exempt. Covered.
- **Engine tests deleted or renamed** (`TestClean_ReasonWording`, `TestHealthy_ReasonCauses`, `TestHealthy_NarrowPathspecIsHealthy`, `TestMatchParentBranch`, `TestOpenParent_NoLivePairForBranch`, `TestStatus_ReportsOptionalJunctionUnhealthy`, `TestOriginCodeTipReadsAgainOnceARefMoves`, `TestHeadContainsWalksAgainForAnotherShaOrAMovedHead`, `TestTreeAnchor`, the engine's `TestDeriveWarpName`/`TestNormalizeWarpURL`/`TestWarpURLTransportIdentity`/`TestResolveEffectiveWarpURL`): only the redundancy report names them, and it is exempt.
- **File headers and test docs of the trimmed tests:**
  - Updated by the diff: cleanreason, healthreason, config_driven_junctions, openparent, codetip, warpbinding_test, clone_test, pushowed_test, `TestRecordsBranchLive`, `TestResetPairCode_RemoteHalf`, `TestBeamCommitsPast`, `TestTaskBranchSlugs`, `TestLandingCommitsBetween`.
  - Left stale: the doc of `TestPull_ReflogJudgesUnpushedAndRewinds` (F1) and the header of junction_pattern_integration_test.go (F2).
  - Still true: the `TestBolt_CommitWritten` doc. Its unborn-HEAD subtest still pins the omission of paths HEAD never held.
- **`IsPushOwed` now feeds the core:** the engine doc at `pushanchored.go:54-55` still lists `ErrPairPushRunning`, `*TakeoversError`, a hand-over and a takeover as not owed. The diff deleted the engine rows that held those claims. The tests lens owns coverage; the doc itself is still accurate. Not a finding here.
- **`checkJunctionHealth` read-error text changed:** it is read by `PairComplete` (`fabric.go:170`), reconcile `pair.UnhealthyReason` (`reconcile.go:188`, passed through to `fabriccore/reconcile.go:501` `addDetail`) and Status `JunctionReason`. No caller matches the old `lstat error:` or `resolve warp link:` text. Covered.
- **`Healthy` now reads config before the branch check:** the `Healthy` doc (`drift.go:20-25`) still holds, since it says each call reads the branches, wired names and junctions afresh. Covered.
- **`PrimeCodeRefusalStands` semantics:** its one caller is `runpusher/targetreads.go:111`, which needs no change. Its doc at `landing.go:55` still holds. Covered.
- **fabriccore `doc.go` additions:** they name each moved rule. "board write" is the repository's own subject (Bolt), so it is not tooling. Covered.
- **fabricengine `doc.go`:** no paragraph names a moved helper as living in the engine. Covered.
- **`reflog.go` header** ("judges what origin did"): `classifyRewrite` remains there as the engine's delegate, so the header still reads true. Covered.
- **PATTERN entries:** none are declared for this round. PATTERN-fabric-core's Tests rule ("A test whose rule a core row covers is deleted from the engine") is what the change applies. No `pattern/` text is left wrong.
- **Commit messages and departures:** no commit carries a `Loosened-Check:` or `Pattern-Departure:` trailer.
  - Commit `847585cbb` says one real case keeps the reflog surviving a fetch, but the fetch-first variant of the rewind case is the one it deleted (F1).
  - Commit `68a29a1a4` says "its tests keep one row per reading", but four error-matching rows were deleted. That is for the tests lens to judge.
  - Two loosened assertions carry no trailer (F3, F4).

**Findings**

- **F1.** LOW · consistency · `internal/fabricengine/pull_integration_test.go:546`
  - The doc of `TestPull_ReflogJudgesUnpushedAndRewinds` still says a rewound branch is refused "before and after its tracking ref was fetched".
  - The diff collapsed the `fetchFirst` loop into one not-fetched case, so the doc is false.
  - The case it dropped is the fetched one, which commit `847585cbb` names as the case it kept.
  - Evidence: `pull_integration_test.go:546`; diff 008 lines 9-97.
- **F2.** LOW · consistency · `internal/fabricengine/junction_pattern_integration_test.go:1-3`
  - The file header says the file "checks the health of each site: reconcile, status, and drift" in a two-junction repository.
  - After the diff deleted `TestStatus_ReportsOptionalJunctionUnhealthy`, the file holds only wiring and pollution tests. No health check of any site remains.
  - Evidence: grep of the file's tests (`TestWireJunctions_MaterialisesMissingWeftTarget`, `TestDetectWarpPollution_*`); diff 007 lines 109-174.
- **F3.** MEDIUM · design · `internal/fabricengine/clone_singlerepo_integration_test.go:283`
  - The assertion `errors.Is(err, fabricengine.ErrWarpBindingMismatch)` on `CloneHub` over a rewritten binding was loosened to `err == nil`, with no `Loosened-Check:` trailer and no measured cause.
  - The sentinel mapping did not change.
  - The only other `CloneHub` mismatch check is on a different flow, the `--reset` path at `warpbinding_clone_integration_test.go:199`, so the join flow's sentinel goes unasserted.
  - Evidence: diff 005 lines 664-673; grep of `ErrWarpBindingMismatch` in tests.
- **F4.** MEDIUM · design · `internal/fabricengine/openparent_integration_test.go:108-116`
  - `TestOpenParent_PrunableParentDirRemoved` drops its assertion that the error names the branch, with no `Loosened-Check:` trailer.
  - `TestOpenParent_NoLivePairForBranch`, the other test of that message, is deleted.
  - The message `no live pair for parent branch %q` is built in the engine (`worktreelist.go:134`), not in any core row, so no test now holds it.
  - Evidence: diff 007 lines 534-586; grep of "no live pair".
- **F5.** NIT · consistency · `_lym/landing/summary.md` ("lose 1239 lines and gain 197")
  - `git diff --numstat ae8ad966..HEAD -- 'internal/fabricengine/*_test.go'` gives 1240 deleted and 198 added.
  - Evidence: the numstat run in the handler's step-1 reading.

**Tool calls**

1. Grep for references to the removed symbols and deleted tests across `.go`, `.md` and `.yaml`. The context lacked a repository-wide search for them. The output was too large, so I repeated it narrowed.
2. Grep of the same names outside `docs/research`, with counts, to find surviving references.
3. Read of the `Healthy` doc in `drift.go`, fabricengine `doc.go` mentions, the `codebinding.go` and `reflog.go` headers, and the `firstUnreached` doc. These are docs of changed functions outside the diff's hunks.
4. Read of the headers of junction_pattern, add_remoteleftover and landing tests, the `IsPushOwed` doc, and the docs of the trimmed tests. These file and test docs were not in the diff.
5. Grep of the test functions and health calls in `junction_pattern_integration_test.go`, to confirm whether its header claim still holds.
