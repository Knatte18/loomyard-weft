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
