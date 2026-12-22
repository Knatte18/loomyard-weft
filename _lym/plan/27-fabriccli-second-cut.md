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
