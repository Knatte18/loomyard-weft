# fabriccore: one walk driver and a table row per outcome

The tests of `internal/fabriccore` get one shared driver for walking a flow, and the small tables shrink to a row per outcome.
Two struct fields that nothing read are gone.
What the package does is unchanged.

| `internal/fabriccore` | Before | After |
|---|---|---|
| Production lines | 15549 | 15545 |
| Test lines | 13041 | 11776 |
| Top-level tests | 147 | 137 |
| Git calls its tests start | 0 | 0 |

## What changes

- `flowwalk_test.go` holds the helpers the flow tests share.
  `walkFlow` replaces the separate loops of the add, cleanup, remote-warp, removal, teardown and records-side landing walks.
- `checkFlowEnds` checks a rule's answer and, where the flow ends, its verdict, so one table does the work of two.
- `CodeHasOrigin` was set in `internal/fabricengine/pairbranch.go` and never read.
  `SeedDropped` was read only by a test; `Dropped` still takes the seed commits.

## What the tables no longer assert

- Which read is asked for next, except where the order is the guard:
  an add takes its lock before it reads the source, and a clone with a reset reads everything it may refuse before it removes the hub.
- The full text of a refusal.
  A way forward that tells the operator to delete, move or replace something is still checked, in full or by the part that says so.

A changed wording or read order in these flows can therefore land unseen by these tests.

## Removed tests

| Test | What covers it now |
|---|---|
| `TestCloneDirectoryRefusal`, `TestUncheckedOutWarpCloneRefusal` | The stop rows `IntoAFile` and `UncheckedOutCode` of `TestCloneFlow`, which call the same rules |
| `TestDeriveWarpName` | The clones over real git in `internal/fabricengine`; the URL forms they do not use are untested |
| `TestRefusal_Error` | The stop rows of `TestCloneFlow` that check a reason with its way forward |
| `TestJunctionNameSets`, `TestAnchorJoin` | The wiring and anchor-change flows over real git in `internal/fabricengine` |
| `TestCodeTipReadKept` | The tests of `internal/pairteardown` that read a kept code tip |
| `TestJudgeJunctionsHealth` | `TestJudgePairHealth`, which reaches the same verdicts; the text for a code worktree is untested |
| `TestBlankMarker` | The blank-marker row of `TestTreeAnchor` |
| `TestWarpURLTransportIdentity` | The `DivergedByTransport` row of `TestWarpBindingVerdict` |
| `TestReconcileVerdicts` | `TestWarpBindingVerdict` for the binding, and the ended rows of `TestReconcileSweepFlow` for a pair's result |
| `TestHubWorkspaceLayout` | `TestStaleBeamWorkspaces` keeps which files are deleted; the folder order in an editor's workspace file needs no test |

The check of when another pair's origin record is read, the unwire result and the search for a branch's checkout also lost their own tables.
The last one now runs in the `AdoptCheckedOut` stop of `TestAddFlow`.

## Narrow tests that stay for a risk

- The parent rows of `TestAddPreflightRules`: no other test drives the refusals of `--parent`,
  and a wrong parent would be recorded in the new pair's origin record.
- The action and origin-record rows of `TestAddFlow`: a local branch replaced from origin loses commits, and the origin record can be written wrong.
- The scratch-link and `RealDirectoryStops` rows of `TestJunctionRules`: wiring must not replace a real file or directory.
- `TestWarpBindingVerdict`, `TestTrimmedWarpBinding`, `TestNormalizeWarpURL` and `TestChooseHubRepoURL`:
  a wrong answer records or uses the wrong code repository.
- `TestClassifyTaskPath` and `TestWorktreeListsLinked`: a pair's worktree taken for a stray path could be deleted.
- `TestRecordPathsPresent` and `TestNewestCommitTime`: small pure rules, one for which records are staged and one for a pair's age.

No test file of `internal/fabricengine` changes.
Its tests were not run by hand; the package compiles without the removed assignment.
All 1723 tests and subtests of `internal/fabriccore` pass.

## Merge danger

**Door:** two-way
**Blast radius:** tests
