# Card 8 — landingshed-rig-flow

**Create:**
- `internal/landingshed/broadrig_test.go`
- `internal/landingshed/localflow_integration_test.go`
- `plan:internal/landingshed_test#newLandingDeps` -> `func newLandingDeps(t *testing.T, h *hubforge.Hub, slug string) landingshed.Deps`
- `plan:internal/landingshed_test#landingRigParentSlug` -> `const landingRigParentSlug = "parent"`
- `plan:internal/landingshed_test#requireParentHolds` -> `func requireParentHolds(t *testing.T, h *hubforge.Hub, slug, rel, content string)`
- `plan:internal/landingshed_test#TestFinalize_LandsALocalLandingAlone` -> `func TestFinalize_LandsALocalLandingAlone(t *testing.T)`

**Edit:**
- `internal/landingshed_test#plainTrackedHub`
- `internal/landingshed_test#commitTrackedFilesAndAddPairs`

**Uses:**
- `internal/landingshed_test#TestFinalize_OverRealHub`
- `internal/landingshed#NewFinalize`
- `internal/landingshed#Deps`
- `internal/fabricengine#Open`
- `internal/fabricengine#Fabric.ReadParentTips`
- `internal/parentlock#ProcessAlive`
- `internal/testkit/tmuxrec#IdleSession`
- `internal/shuttleengine#Runner`
- `internal/hubforge#CopyRegistered`
- `internal/hubforge#Registration`
- `internal/hubforge#AddPair`
- `internal/configengine#Set`
- `internal/gitrepo#Repo.RefSHA`
- `internal/gitkit#CommitFile`
- `internal/fabricengine/broadrig_test.go`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `2-landingcore-finalize-steps`
- `3-landingcore-queue-choices`
- `4-landingcore-gate-fixer-choices`
- `5-landingcore-owner-preverify`

**Intent:**
Give `internal/landingshed` its one rig (D5) and its one flow, a local landing alone (D6).

The rig, `internal/landingshed/broadrig_test.go`, is an untagged support file of the external test package `landingshed_test`,
since `internal/hubforge` depends on `landingshed` and an internal test importing it is an import cycle (D5).
It follows `internal/fabricengine/broadrig_test.go`.

- `plainTrackedHub` and `commitTrackedFilesAndAddPairs` move from `finalize_integration_test.go` into the rig unchanged, so the hub template is still built once per test binary and copied by `hubforge.CopyRegistered`;
  `TestFinalize_OverRealHub` and `TestFinalize_RemovesIgnoredLeftoversOfADeletedDirectory` keep calling them.
- `newLandingDeps` builds the `Deps` of the flow over the copied hub's task pair and parent pair (`landingRigParentSlug`), with production values only, as D6 lists:
  `OpenFabric` and `OpenParentFabric` over `fabricengine.Open` for the two worktrees, `ReadParentTips` from the parent fabric's `ReadParentTips`,
  the description, worktree, scratch and stencils paths of the pair, a `parentlock.Store` whose `Alive` is nil, so liveness falls through to `parentlock.ProcessAlive`, with an owner naming the test process,
  and for `Shuttle` the `shuttleengine.Runner` of a `tmuxrec.IdleSession`, the session stand-in for seams a test builds but never drives, since the flow reaches no conflict.
  `Queue` and `MemberDeps` stay nil, so the run lands alone; `LandLocally`, `ParentOwner`, `HandOver`, `OwnedElsewhere` and `AdoptSubject` stay nil with `PushSkipped` false;
  `VerifyCommand` stays nil, so no gate runs.
  `TaskHead`, which `readMergeBefore` (`internal/landingshed/parentmerge.go:34`), called from `mergeParent` (`finalize.go:1394`), calls with no nil guard, reads the task branch's tip
  through `gitrepo.New(<task worktree>).RefSHA` of the task branch's local ref, the exported reader production's seam calls.
  The other seams the path reads stay nil, each with the meaning its nil guard states:
  `ParentHoldsTaskWork` reads as not held (`parentHoldsWork`, `finalize_owner.go:24-29`), `IsAncestor` holds no commit (`parentHoldsCommit`, `landingrecord.go:23-28`),
  `ChangedPaths` skips the overlap and the empty-diff reads, and `RecordsHead` is never read, since with `Queue` nil the run joins no queue.
  With `LandLocally` nil, `decideHandOff` sends the landing down `pushParent`'s records branch and Finalize skips each nil owner seam, so the flow starts no pusher process.
  Landing config the flow needs is written through `configengine.Set` over the owner's template, never as text (D5).
  It never calls `newFinalizeAt` or `NewTestDeps`, which carry `shedfake.MergeShuttle`, the always-alive store and the git closures D4 removes.
- `requireParentHolds` asserts that the parent's code branch holds a file at a content, read through git.

`TestFinalize_LandsALocalLandingAlone` is a tier1 test of `landingshed_test` (it opens with `tiergate.Require(t, 1)`), entering through the exported `NewFinalize` and its `Call`.
It lives in `internal/landingshed/localflow_integration_test.go`, a `tier1` file, since the rig's support file holds no test function.
Its `t.Run` steps: the task commits a change, and Finalize lands it alone (the merge, the guarded fast-forward of the parent's checkout, the records hand-off down the records branch),
asserting the outcome `Done`, the parent's tip and the file it holds.
A second call on the landed parent is no step of it: `TestFinalize_OverRealHub`'s "an already landed parent is idempotent" holds that and stays.
It asserts outcomes and repository state, never the text of a message (D6).
No flow covers what D4 keeps as standing fakes, and `finalize_integration_test.go` keeps its `shedfake.MergeShuttle` use (D6).

The flow is a new top-level test of `internal/landingshed`, whose count then rises before its cut card lands:
run `lym gate baseline raise github.com/Knatte18/loomyard/internal/landingshed --reason <why>` naming the test and its subtest calls, and add the line to the figures file's `## Baseline rises` (D8).

**ImpactSummary:** Test-only: two hub builders move from finalize_integration_test.go into the new rig file, their two callers unchanged, and one tier1 flow joins the external test package.

**Commit:** 8: Add landingshed's rig and its local-landing flow
