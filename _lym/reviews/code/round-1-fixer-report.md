---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed teardown_lock row set fabriclayout.PairPush{LockWait: 20ms}, but LockWait bounds only the push lock (pushtypes.go:138); the teardown lock is bounded by TeardownWait, so the row sets TeardownWait: 20ms with LockWait unbounded. The gone row also registers an in-test run ledger that holds no run (`emptyRunLedger`), since judging a gone branch's entry reads the run ledger through a replayer that this package's tests never registered, and the board's own replayer sits in a package above fabric. Only one new gitkit call was added, so builderCallCap went from 63 to 64."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Burler fixer-report, code round 1

## Changes

- **F1** (`5d4703f1e`): `broadsync_test.go` gains `syncPushWith`, which `syncPush` now calls, and three rows in `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`.
  - `HeldTeardownLockIsTeardownLockAndOwed` holds the pair's teardown lock through `lock.AcquireWriteLock` and pushes with `TeardownWait: 20ms`.
  - `RecordsBranchGoneFromOriginIsGoneAndKeepsTheLocalCommits` deletes the records branch on origin.
  - `RecordsBranchWithAnotherAnchorOnOriginIsAnchorChange` commits another `lymcwd.AnchorFileName` on origin's records branch.
  - Each row asserts the class, the failed-push record, the owed state and the tips of both origins and both worktrees.
  - `builderCallCap` is 64 in `builderbudget_test.go`.
  - Red-check: I broke each class where its producer sets it (`fabriccore/pushside.go` for gone and anchor_change, `fabricengine/pushanchored.go` for teardown_lock) and ran the rows through `lym gate test --tier 1 ./internal/fabricengine`.
    The gone row failed with the class off, the anchor row failed with "class other; want anchor_change", and the teardown row failed with "class other; want teardown_lock".
    All breaks were restored, and `git diff` showed only the intended changes.
- **F2** (`af22b957a`): the four stale citations in `pattern/PATTERN-run-fsm.md` point at the surviving tests, and the single-repository sentences naming deleted tests are gone from `pattern/PATTERN-single-repo-hub.md`.
  The last bullet of that file's lifecycle rule said the deleted tests ran each verb over a one-repository builder, so I dropped it as well.
- **F3 and F6** (`9811a7734`):
  - `mustGit` sets `gitkit.FixtureGitEnv=1` on the process.
  - `originTip` moved below `finish()` in `broadlocks_test.go`.
  - `traced` returns the zero value and a wrapped error when `MkdirAll` fails, in place of `t.Fatalf`.
  - Not red-checked: these are corrections to the counting run's attribution and to where a failure is reported, and only a counting run or a failed `MkdirAll` would show them.
- **F4**: `_lym/landing/summary.md` states that `lym gate test --tier 1 ./internal/fabricengine` passes, lists the three new push classes and carries the cap of 64.
  `lym loom validate-description` answers ok.
  The file sits under `_lym`, so it is not committed.
- **F5** (`aa071a16c`): the expected parent tag is the literal `"archive-owner/" + slug + "/" + merge[:12]`.
  Red-check: with `OwnerArchiveTagName` returning another slug segment, `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver/HandsOverTheUnpushedTipsUnderOwnerTagsAndResetsTheParent` failed with "parent tag = archive-owner/handed-over-x/...; want archive-owner/handed-over/...".
  The break was restored.
- **F7** (`fc9e3cced`): the four comments no longer claim a test use.
- **F8** (`65db2ffb1`): `hub.go` and `seed.go` name broad engine tests.
- **Self-check follow-up** (`ae37884cf`): the same defect stood at `pendingflags.go`, `cleanup.go`, `cleanupremotewarp.go` and `destroy.go`, and the junction comment kept a sentence that only explained the dropped one.
  The comments are corrected, and `go vet ./internal/fabricengine` is clean.

- **Gate repair**: `TestFabricTests_ImportNothingAboveFabric` refused the `boardkit` import in `broadsync_test.go`.
  The gone row now registers `emptyRunLedger`, a replayer defined in that file whose ledger holds no run, once per process.
  `lym gate test --tier 1 ./internal/fabricengine` passes all 53 targets, and `lym gate test --tier 0 ./internal/fabriccore ./internal/fabricengine` passes, the import guard included.
  The gone row's red-check stands: it failed with the class broken before the ledger changed, and the ledger only supplies the empty run set that row reads.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the junction comment kept a sentence that explained the dropped one. Fixed.
- fix-consistency, LOW: `PATTERN-single-repo-hub.md` keeps rules whose holding tests are deleted. Deferred, see below.
- fix-proposal, LOW: the `spawnDetachedPushFn` comment named a test seam no test uses. Fixed in the follow-up, which words it by what the variable does.
- fix-affected-set, MEDIUM: four more comments named test uses no test makes. Fixed in the follow-up.
- fix-affected-set, LOW: `docs/benchmarks/test-redundancy.md:795` and the `docs/research` reports cite deleted tests. Disputed.
- fix-affected-set, LOW: `docs/benchmarks` and `docs/research` still say live-state. Disputed.
- fix-proposal: the `refill` field of `leftoverSeam` is now set by no test. Left as it is: removing a dead field is a production change outside this review.

## Disputed

- fix-affected-set, LOW, ground `every fix worse`: `docs/benchmarks/test-redundancy.md:795` and the `docs/research` reports are dated measurement reports.
  Editing their citations would falsify what they record of the run they describe.
  Evidence: `docs/benchmarks/test-redundancy.md:795`, `docs/benchmarks/test-redundancy.md:637`.

## Deferred

- fix-consistency, LOW, `pattern/PATTERN-single-repo-hub.md`: the file's rules for the namespace, the clone and the lifecycle no longer name a test that holds them, because no engine test builds a one-repository hub.
  The reviewer's Rejected section records the loss of that coverage as the parent's to weigh.
  What would close it: the run's parent decides whether the pattern keeps rules with no holding test, or the one-repository coverage returns elsewhere.

## Rulings

None.
