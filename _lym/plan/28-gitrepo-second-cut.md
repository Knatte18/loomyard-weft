# Card 28 — gitrepo-second-cut

**Edit:**
- `internal/gitrepo#`
- `pattern/PATTERN-tent-git-writes.md`
- `pattern/PATTERN-single-repo-hub.md`
- `pattern/PATTERN-gitrepo-client-boundary.md`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/testkit/scankit#RequireFixtureBuilderCap`
- `internal/reportengine#TestLandingJoiner_HoldsNoParsedBoard`

**After:**
- `25-landingshed-second-cut`
- `26-pairteardown-second-cut`
- `27-fabriccli-second-cut`

**Intent:**
Cut `internal/gitrepo`'s test code a second time, under the decision record's entry of 2026-12-22 "The change must cut test code".
Go through every test the figures file lists as kept for the package, and through the package's other old tests.

Keep rule, which replaces that of cards 20 to 23 and of the record's D4, D7 and its entry on card 21:

1. A test whose rule a row or a flow step holds is deleted, also when it checks message wording, call order, call counts or one past finding besides.
2. When such a test alone checks a real outcome, such as lost work, a wrong ref, a wrong owner or a skipped refusal, that check moves into an existing row or flow step as a few lines, and the test is deleted.
3. A test stays only when neither is possible, such as one over a standing fake for GitHub or an LLM session; the figures file names it with its reason.
4. Tests this change added that repeat each other, a row and a flow step proving the same choice included, are folded to one.
5. Helpers, rigs and stand-ins nothing uses afterwards are deleted.

No test is deleted before each of its real-outcome checks stands in an existing row or flow step.
No redundancy run is made.
No production behaviour changes; production code changes only by deleting what nothing calls after the cut.

Line floor: cut at least 2000 lines from the package's `*_test.go` files, `wc -l`, which hold 10012 before this card, net of the lines the card adds to test files of other packages.
The floor rises to what cards 25 to 27 left of 3621 lines, when that is more:
the test lines of the six packages and `internal/landingcore` together go from 63520 to at most 59899.
No rule loses its last holder to reach the floor.
When rules 1 to 5 do not allow the floor, land what they allow, and record the shortfall in the figures-file part with the check that each large kept test cannot move.

Candidates to read check by check, whose saving is unverified: `TestMergePrimitives`, `TestHistoryReads`, `TestGitReads`, `TestCommitAndReadPrimitives` and `TestReportReads`.

What stays:

- `parity_test.go` and `gogit_test.go` (D6);
- the source scans `gogitcaller_test.go` and `noforceadd_test.go` (D7);
- `TestPush`, `TestPush_AFailedRecordAfterALandedTransferStillSucceeds`, `TestOwnBranchPlumbing`, the `newBareRemote`, `newRepoWithRemote` and `cloneFromBare` bindings and `branchSHA`,
  because `7fb00112a`, which rewrites those tests, is not an ancestor of the branch (the overview's decision on its push tracking writes).

Then:

- Lower `builderCallCap` in `internal/gitrepo/builderbudget_test.go` to the new count; the cap check passes any count below the cap, so nothing else does it.
- Update `internal/gitrepo/doc.go`.
- Search `pattern/`, `internal/`, `cmd/` and `docs/research/no-fake-other-modules*` with `grep -rnw` for each deleted test's, helper's and test file's name, and change each hit to the row or step that now holds the rule, or drop the mention.
  Known places are `pattern/PATTERN-single-repo-hub.md`, `pattern/PATTERN-gitrepo-client-boundary.md` and `pattern/PATTERN-tent-git-writes.md`.
  Dated measurement reports stay as they are.
- Rewrite the `### gitrepo` part of the figures file's `## Deleted tests`: each deleted test with the row or step holding each rule, and each kept test with its reason.

Checks the card moves into tier0 rows add under 0.3 seconds to one tier0 run.

**ImpactSummary:** Test-only across internal/gitrepo's test files and doc.go, plus the test names in the pattern entries; production changes only by deleting code nothing calls.

**Commit:** 28: Cut gitrepo's tests to the rows and flow steps that hold their rules
