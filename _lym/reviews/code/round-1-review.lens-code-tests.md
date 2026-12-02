```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or moves, find the test that would fail if it broke, and flag narrow tests.

**Per critical behaviour, the test that pins it**

- **Whether a failed seed push may have landed** (deciding wrongly leaves origin holding a seed ref with no hub): `TestSeedPushMayHaveLanded`, `internal/fabriccore/seedpush_test.go:14`. Pinned.
- **What is done about an unanswered seed push** (list first, withdraw the pushed tip, keep the hub at the leased tip, roll back, lost lease on the board): `TestJudgeUnansweredSeedPush`, `internal/fabriccore/seedpush_test.go:42`. Pinned in the core.
- **The engine loop that runs that verdict**, `settleUnansweredSeedPush` in `internal/fabricengine/destroy.go`: none. It feeds the listing into the facts, calls withdraw, returns the kept error, and wraps `gitrepo.ErrLeaseRejected` around the lost-lease rollback, which `seedPushCause` branches on. No test anywhere drives it; a grep of `internal` and `cmd` tests for seed push finds only the core test.
- **Origin target selection**: `TestChooseOriginTargets` and `UntrackedBranchesAreDropped`, `internal/fabriccore/origintargets_test.go`. Pinned: hub scope, unmarked detached pair, run scope asking for its parent, run scope with and without a parent, no-pair refusal, absent pair. The engine side is driven by `broadreconcile_test.go` and `boardengine/originreconcile_integration_test.go`.
- **Pushed-path filter of a records commit** (`git add` fails on one unmatched entry): `TestFilterWeftPathspec`, `internal/fabriccore/weftpathspec_test.go:13`. Pinned.
- **Sibling census that keeps shared exclude lines** (same anchor, other anchor, list failure, unread sibling anchor, scratch present or uninspectable): `TestExcludeLines/SiblingCensus`, `internal/fabriccore/excludelines_test.go:152`. Pinned.
- **Records-worktree dirt that refuses a removal** (guards uncommitted work): `TestSiblingDirtPathspec`, `internal/fabriccore/removal_test.go:111`, plus the existing `TestRefuseRemoval`. Pinned.
- **Blank-marker refusal before wiring, and its precedence over an unread committed marker** (prevents a second junction set): `RefusedMarker`, `BlankMarkerRefusalWinsOverAnUnreadCommittedMarker` and `UnreadCommittedMarker` in `TestReconcileSweepFlow`, `internal/fabriccore/reconcile_test.go:234-240`. The new migrated read is pinned by `CommittedAnchorIsReadAgain`, `reconcile_test.go:150`.
- **Warp binding verdict**: rows in `TestReconcileVerdicts`, `reconcile_test.go:29-36`. It is advisory and not critical. The rows still assert literal values and are not loosened.
- **Junction verdict of a code worktree**: `TestJudgeWarpJunctions`, `internal/fabriccore/health_test.go:185`.
- **What a stopped branch's way forward needs read**: the `StopReads_*` rows in `TestFailedPushWayForward`, `internal/fabriccore/failedpush_test.go:190`. Not critical; added as rows to the existing test.

**Findings**

1. MEDIUM · design · `internal/fabricengine/destroy.go` (`settleUnansweredSeedPush`, around lines 1848-1884): the engine side of an unanswered seed push has no test. Breaking it leaves origin holding a seed ref with no hub, or drops the `ErrLeaseRejected` sentinel the board's lost-lease way forward depends on. The core rows cover the verdict but not the engine's listing, its withdraw call, or the sentinel wrap. Evidence: `destroy.go:1874-1884` (loop and wrap) and `seedPushCause` at `destroy.go:1930`; a grep of `internal` and `cmd` `*_test.go` for `seedPush|SeedPush|lost its lease|board stands at another tip` matches only `internal/fabriccore/seedpush_test.go`.
2. LOW · consistency · `internal/fabriccore/health_test.go:185`: `TestJudgeWarpJunctions` is a narrow new top-level test beside `TestJudgeJunctionsHealth` (`health_test.go:160`). Its `ConfigLoadFailureIsNamedAsWarp` and `UnhealthyJunctionIsNamedAsWarp` rows re-drive the config-load and missing-junction cases that `TestJudgeJunctionsHealth` already asserts at `health_test.go:167-182`. The two should merge into one table test: keep `TestJudgeWarpJunctions`'s rows and drop the overlapping assertions in `TestJudgeJunctionsHealth`.

No tautological expectation and no loosened assertion turned up in the new or changed tests: every expected value is a literal or a literal template.

Tool calls:
1. Grep of `internal` tests for seed-push hooks and messages, `fabricengine` tests for `ErrLeaseRejected`, reconcile tests for blank markers, and engine sibling, detached and unwire tests: the manifest held no engine test search for these behaviours.
2. Grep of `internal` and `cmd` tests for seed-push names and messages, and of `broadreconcile_test.go` for marker, detach and parent cases: to confirm no test outside fabric drives the unanswered seed push, and to see what the broad reconcile test covers.
3. Grep of `fabricengine` and `boardengine` tests for run-scope reconcile, anchor markers, `DropLocal` and unwire: to find which engine tests drive the moved target-selection and marker glue.

Throwaway repositories created: none.
