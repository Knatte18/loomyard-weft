# Cut the landing and fabric tests a second time, below their size before the first round

`test-cut-landing-second-round` · Task · enhancement, testkit · draft

Depends on: [`test-cut-landing-fabric`](design-test-cut-landing-fabric.md)

The operator said on 2026-12-22 that the test cut of the landing and fabric packages shall cut test code, not add to it.
The first round left the packages with more test lines than before: 63,520 against 59,900.
It kept an old test whenever a new row or flow lacked any one check of it.
This task is the second round, on the tree the first one landed.

## How to run it

- The four package parts below are independent, except for the figures file: hand each package to its own subagent, and let one session write `docs/benchmarks/test-cut-landing-fabric.md`.
- The parts were written as plan cards of the first round. "The decision record's entry of 2026-12-22" is this body, and D-numbers and card numbers name that run's decision record and plan.
  Their keep rule, numbered 1 to 5, is the rule here.
- Line counts are from before the first round landed. Count again first, and keep each floor as the lines to cut.
- Where a part names tent code or a PATTERN entry that has since been removed, drop that step.
- After the four parts, measure again as the last part says.

## Done when

- The test lines of the six packages and `internal/landingcore` together are fewer than the 59,900 before the first round.
  When the keep rule does not allow that, say so in the change description with the largest kept tests and why each stays.
- No rule is left untested.
- Every gate passes.

# Card 25 — landingshed-second-cut

**Edit:**
- `internal/landingshed#`
- `internal/landingcore#`
- `docs/research/no-fake-other-modules/loom-landing.md`
- `pattern/PATTERN-tent-exits.md`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/testkit/scankit#RequireFixtureBuilderCap`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestLandingDeps_EveryFieldPopulated`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**After:**
- `24-measure-after`

**Intent:**
Cut `internal/landingshed`'s test code a second time, under the decision record's entry of 2026-12-22 "The change must cut test code".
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

Line floor: cut at least 900 lines from the package's `*_test.go` files, `wc -l`, which hold 16413 before this card, net of the lines the card adds to test files of other packages.
No rule loses its last holder to reach the floor.
When rules 1 to 5 do not allow the floor, land what they allow, and record the shortfall in the figures-file part with the check that each large kept test cannot move.

Candidates to read check by check, whose saving is unverified: `TestFinalize_StuckReasons`, `TestFinalize_OwnerChecks` and `TestFinalize_ConfigChangeNotice`.

What stays:

- the standing fakes of D4 for GitHub and LLM sessions (`fakeFixerSeats`, `shedfake.MergeShuttle`, `fakePullRequestAPI` and the resolvers' conflict paths), with the tests no row or flow step can replace;
- the guard and source-scan tests (D7).

No `internal/landingcore` row holds the rules of `autorun_test.go`, `TestParentMergeTip` and `finalize_landingrecord_test.go`: each rule moves into an existing row or flow step before its test goes, else the test stays and the figures file says why.

Then:

- Lower `builderCallCap` in `internal/landingshed/builderbudget_test.go` to the new count; the cap check passes any count below the cap, so nothing else does it.
- Lower or remove `internal/landingshed/finalize.go`'s entry in `cmd/lym#fileLengthRatchet` when the file shrinks (`PATTERN-file-length`).
- Update `internal/landingshed/doc.go`, and `internal/landingcore/doc.go` where it changes.
- Search `pattern/`, `internal/`, `cmd/` and `docs/research/no-fake-other-modules*` with `grep -rnw` for each deleted test's, stand-in's and test file's name, and change each hit to the row or step that now holds the rule, or drop the mention.
  An inventory row is never dropped (D11): a removed stand-in's row says done and names what replaced it, a kept one names only the tests still there, and no row names a deleted file.
  Known places are the `landingshed` section of `docs/research/no-fake-other-modules/loom-landing.md` and `pattern/PATTERN-tent-exits.md`.
  Dated measurement reports stay as they are.
- Rewrite the `### landingshed` part of the figures file's `## Deleted tests`: each deleted test with the row or step holding each rule, and each kept test with its reason.

Checks the card moves into tier0 rows add under 0.5 seconds to one tier0 run.

**ImpactSummary:** Test-only across internal/landingshed's and internal/landingcore's test files and doc.go, plus the places that name a deleted test or stand-in; production changes only by deleting code nothing calls.

**Commit:** 25: Cut landingshed's tests to the rows and flow steps that hold their rules
# Card 26 — pairteardown-second-cut

**Edit:**
- `internal/pairteardown#`
- `docs/research/no-fake-other-modules/loom-landing.md`
- `pattern/PATTERN-run-fsm.md`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/testkit/scankit#RequireFixtureBuilderCap`

**After:**
- `25-landingshed-second-cut`

**Intent:**
Cut `internal/pairteardown`'s test code a second time, under the decision record's entry of 2026-12-22 "The change must cut test code".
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

Line floor: cut at least 700 lines from the package's `*_test.go` files, `wc -l`, which hold 7085 before this card, net of the lines the card adds to test files of other packages.
No rule loses its last holder to reach the floor.
When rules 1 to 5 do not allow the floor, land what they allow, and record the shortfall in the figures-file part with the check that each large kept test cannot move.

Candidates to read check by check, whose saving is unverified: `TestReadRun` and `TestTeardown_OriginSeams`.

What stays:

- `closeRecordingAPI`, the standing fake for GitHub (D4), with `TestCloseOpenPullRequest`;
- the check that `Teardown` and `EndForCancel` call the pull-request close, which no flow reaches, unless a row holds it;
- the tier2 test (D6) and the guard tests of `teardown_enforcement_test.go` (D7).

Before their tests go, these checks move, else the test stays and the figures file says why:
`TestEndBeforeSessionDown`'s refusal of a running unpaused run and its spared dobby, and `TestRemovePair_ClearStray`'s deletion of a stray directory.

Then:

- Lower `builderCallCap` in `internal/pairteardown/builderbudget_test.go` to the new count; the cap check passes any count below the cap, so nothing else does it.
- Update `internal/pairteardown/doc.go`.
- Search `pattern/`, `internal/`, `cmd/` and `docs/research/no-fake-other-modules*` with `grep -rnw` for each deleted test's, stand-in's and test file's name, and change each hit to the row or step that now holds the rule, or drop the mention.
  An inventory row is never dropped (D11): a removed stand-in's row says done and names what replaced it, a kept one names only the tests still there, and no row names a deleted file.
  Known places are the `pairteardown` section of `docs/research/no-fake-other-modules/loom-landing.md`, `pattern/PATTERN-run-fsm.md` and the comment in `internal/pairteardown/followup.go`.
  Dated measurement reports stay as they are.
- Rewrite the `### pairteardown` part of the figures file's `## Deleted tests`: each deleted test with the row or step holding each rule, and each kept test with its reason.

Checks the card moves into tier0 rows add under 0.3 seconds to one tier0 run.

**ImpactSummary:** Test-only across internal/pairteardown's test files and doc.go, plus the places that name a deleted test or stand-in; production changes only by deleting code nothing calls.

**Commit:** 26: Cut pairteardown's tests to the rows and flow steps that hold their rules
# Card 27 — fabriccli-second-cut

**Edit:**
- `internal/fabriccli#`
- `internal/fabriccore#`
- `docs/research/no-fake-other-modules/fabric-batten.md`
- `pattern/PATTERN-tent-git-writes.md`
- `cmd/lym#cwdMutationSubjectFiles`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/testkit/scankit#RequireFixtureBuilderCap`

**After:**
- `26-pairteardown-second-cut`

**Intent:**
Cut `internal/fabriccli`'s test code a second time, under the decision record's entry of 2026-12-22 "The change must cut test code".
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

Line floor: cut at least 500 lines from the package's `*_test.go` files, `wc -l`, which hold 7681 before this card, net of the lines the card adds to test files of other packages.
No rule loses its last holder to reach the floor.
When rules 1 to 5 do not allow the floor, land what they allow, and record the shortfall in the figures-file part with the check that each large kept test cannot move.

Candidates to read check by check, whose saving is unverified: `TestCommand_CleanupRemoveScenario`, `TestCommand_CloneFlow` and `TestCommand_PushAndSyncFlow`.

What stays:

- `anchorFake`'s standing seams for reed, dobbies, hibernation, relay and gates (D4), with the rows no other row or flow step can replace;
- `requiredseams_integration_test.go` (D6);
- the guard and source-scan tests (D7).

Then:

- Lower `builderCallCap` in `internal/fabriccli/builderbudget_test.go` to the new count; the cap check passes any count below the cap, so nothing else does it.
- Update `internal/fabriccli/doc.go`, and `internal/fabriccore/doc.go` where it changes.
- When `internal/fabriccli/cli_test.go` is deleted, remove its entry from `cmd/lym#cwdMutationSubjectFiles` and its path from that guard's `//lym:watch` line, since the guard fails on a listed file that is gone.
- Search `pattern/`, `internal/`, `cmd/` and `docs/research/no-fake-other-modules*` with `grep -rnw` for each deleted test's, stand-in's and test file's name, and change each hit to the row or step that now holds the rule, or drop the mention.
  An inventory row is never dropped (D11): a removed stand-in's row says done and names what replaced it, a kept one names only the tests still there, and no row names a deleted file.
  Known places are the `fabriccli` section of `docs/research/no-fake-other-modules/fabric-batten.md` and `pattern/PATTERN-tent-git-writes.md`.
  Dated measurement reports stay as they are.
- Rewrite the `### fabriccli` part of the figures file's `## Deleted tests`: each deleted test with the row or step holding each rule, and each kept test with its reason.

Checks the card moves into tier0 rows add under 0.3 seconds to one tier0 run.

**ImpactSummary:** Test-only across internal/fabriccli's and internal/fabriccore's test files and doc.go, plus the places that name a deleted test or stand-in; production changes only by deleting code nothing calls.

**Commit:** 27: Cut fabriccli's tests to the rows and flow steps that hold their rules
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
# Card 29 — measure-after-second-cut

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `1-measure-before`
- `28-gitrepo-second-cut`

**Intent:**
Measure the after figures again, by card 1's rules, once the second cut cards have landed.

1. For each of `internal/landingshed`, `internal/fabriccore`, `internal/fabricengine`, `internal/fabriccli`, `internal/pairteardown` and `internal/gitrepo`, one at a time,
   run `lym gate test --no-carry --tier 1 ./internal/<package>` and, right after it, take `latest.git_calls` of the package's tier 1 row in `lym gate report --slug test-cut-landing-fabric`'s `package_costs`,
   with the call's test count and start time.
2. Count each package's test lines and top-level tests other than `TestMain` as card 1 did, and the same for `internal/landingcore`.
   `internal/landingcore` and `internal/fabriccore` state tier1 git calls as none.
3. Rewrite the `## After` rows of `docs/benchmarks/test-cut-landing-fabric.md`, and its text with this run's date and host.
   A package the gate finds past its cost baseline is raised with `lym gate baseline raise github.com/Knatte18/loomyard/internal/<package> --reason <why>` and named with its reason in `## Baseline rises` (D8).
4. State in `## After` the total test lines of the touched packages, `internal/landingcore` included, against the Before total of 59900.
   The total is below 59900.
   When it is not, do not report the cut as made: stop and report the shortfall to the run's parent, with the reasons each cut card recorded.

This card changes no code and adds no test.

**ImpactSummary:** One record file's after figures are rewritten; no code or test changes.

**Commit:** 29: Record the after figures of the second cut
