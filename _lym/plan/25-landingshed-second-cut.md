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
