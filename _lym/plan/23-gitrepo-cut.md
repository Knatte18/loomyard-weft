# Card 23 — gitrepo-cut

**Create:**
- `plan:internal/gitrepo_test#builderCallCap` -> `const builderCallCap = 0`
- `plan:internal/gitrepo_test#TestGitrepoTests_StayWithinTheBuilderCallCap` -> `func TestGitrepoTests_StayWithinTheBuilderCallCap(t *testing.T)`

**Edit:**
- `internal/gitrepo#`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/testkit/scankit#RequireFixtureBuilderCap`
- `internal/reportengine#TestLandingJoiner_HoldsNoParsedBoard`

**After:**
- `17-gitrepo-rules`
- `18-gitrepo-rig-flows`
- `19-redundancy-reports`
- `22-fabriccli-cut`

**Intent:**
Cut `internal/gitrepo`'s per-operation tier1 tests that card 18's family flows hold (D1, D7) by the saved report `.scratch/test-redundancy-test-cut-landing-fabric-gitrepo.md`, and put every repository builder on the rig (D5).
This card touches the package's `_test.go` files and its `doc.go`.

1. Delete a per-operation tier1 test when a step of `TestReadsFlow`, `TestLocalWritesFlow`, `TestPushAndFetchFlow`, `TestRemoteRefsLockFlow` or `TestTreeStreamFlow`, or a row of card 17, holds its rule, or when it pins wording (D7).
   The push tests `7fb00112a` added or changed go to the push flow's fold on D7's terms once that commit merges: a test of them whose step the flow lacks stays.
2. Keep `parity_test.go`, `gogit_test.go` (D6), the source scans `gogitcaller_test.go` and `noforceadd_test.go` (D7) and the tier0 tables.
3. Replace every near-parallel builder with the rig's: `newRepo`, `newEmptyRepoFixture`, `newStandaloneRepo`, `newLinkedParityFixture`, `newBareRemote`, `newRepoWithRemote`, `cloneFromBare`, `publishedClone`, `featureClone`, `newPushedMainClone` and `newRefusingRemoteClone`,
   those of `gogit_test.go` and `parity_test.go` included (D5): each kept caller calls the rig, and a builder whose setup the rig lacks, such as the refusing remote's hook or the linked worktree, becomes a rig member.
   Delete every helper nothing uses after the cut.
4. `builderbudget_test.go` (tier0, package `gitrepo_test`): `TestGitrepoTests_StayWithinTheBuilderCallCap` calls `scankit.RequireFixtureBuilderCap` over `internal/gitrepo` with `builderCallCap` at the post-cut count of its tests' `gitkit` calls, which the helper counts beside `hubforge` calls (D7); the `0` is a placeholder.
   It advises extending the family's flow. It adds under 0.3 seconds to one tier0 run.
5. `internal/gitrepo/doc.go` gains a paragraph on the rig, the family flows and the push rule rows.
6. Run the report again with the same command and add a `### gitrepo` part to the figures file's `## Deleted tests`, naming for each deleted test file the flow step or row now holding each rule (D7).

**ImpactSummary:** Test-only across internal/gitrepo's test files and doc.go; production code and the kept parity, go-git and scan tests' assertions are unchanged.

**Commit:** 23: Cut gitrepo's per-operation tests to the family flows
