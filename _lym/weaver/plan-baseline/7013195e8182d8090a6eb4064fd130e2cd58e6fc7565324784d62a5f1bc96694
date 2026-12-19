# Card 14 — claude-cut

**Edit:**
- `internal/shuttleengine/claudeengine#`
- `docs/research/no-fake-other-modules/shuttle-reed.md`

**After:**
- `9-root-cut`
- `10-claude-rig`
- `11-claude-slice-rule`
- `12-claude-prepare-flow`
- `13-claude-hook-table`

**Intent:**
Cut `claudeengine`'s narrow tests (D6) from the redundancy report, one card for the package, as card 9 does for the root package.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shuttleengine/claudeengine -out .scratch/test-redundancy-test-cut-shuttle.md`, with the tags the overview's `## Shared Decisions` gives.
   Record the stderr line `redundancy: <pkg> (<n> tests)` and the report's whole candidate table,
   the `Covering tests` column included, in the change description before step 5 overwrites the package's section.
2. Delete each listed candidate whose rule a kept row or flow holds: `TestSliceReason`, `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`, `TestHookCommands_RunUnderTheirShell`, or the corpus replay `TestCorpus_ReplaysEachTurnEnd`.
   `TestPrepare_WritesTheManifest` and the `TestPrepare_*` tests of `settings_test.go` are judged against the flow card 12 widened.
   A narrow parser or classifier test goes when a recorded corpus case asserts the same outcome over a case that reaches the same branch;
   otherwise its case becomes a row over the parser in the parser's kept table test, with the inline line it has.
   No case is added to the corpus from a hand-written line.
   Delete too each test that re-checks a lower package's answer, such as `internal/shellguard`'s rows or `internal/configengine`'s layering, pins static wording, or exists for one past finding that guards nothing critical.
   A test carrying `//testtiming:keep` is judged like any other.
   A listed candidate deleted for a rule a kept row or flow holds goes only when every test its `Covering tests` column names
   stays after the cut, a row marked Removable included, since the cut also deletes tests outside the removable set;
   otherwise it stays, or its case becomes a row of a test that stays.
   Any other deletion, such as of a test the table does not list, a wording pin, a lower package's answer or a past finding,
   names in the change description the staying test or row that reaches the same branch, read in the code,
   or why it guards nothing.
3. Keep: `TestClaude_HolderInAnotherPIDNamespace` in `resume_linux_test.go`;
   the `tier3` contract tests, `TestUsageEndpoint_Contract` among them;
   the row of `TestReadSession` that holds `internal/testkit/shuttlefake/tokencount-run-reads.json` to the real reader, with the `testdata/tokencount-run` transcripts it reads;
   and every recording under `internal/shuttleengine/claudeengine/testdata/` a `tier0` test still reads.
   A recording whose only reader goes with no rule moving goes with it; a hand-written fixture that names no source and carries no real session's ids goes when nothing reads it.
   A case that guards something critical keeps a row.
4. Fold the builders of `lines_test.go` that write one shape into one, and delete every helper and fixture nothing reads after the cut.
5. Run the report again, with the same tags and `-out`, and record its stderr line and candidate table as in step 1.
   This run lists only tests that remain and prints no covered blocks, so it cannot show lost coverage;
   it is recorded evidence only.
   Check with `grep` that every covering test named for a candidate deleted for a held rule still exists;
   where one does not, restore the candidate, or fold its case into a row of a staying test.
   The change description's `claudeengine` list names, per deleted test, the row or flow holding its rule and the kept assertion that fails on its break, or the reason it guards nothing.
6. Update the `claudeengine` rows of `docs/research/no-fake-other-modules/shuttle-reed.md`, and any comment or `internal/shuttleengine/claudeengine/doc.go` line, that name a test, file, helper, fake type or fixture card 10 moved, card 13 removed or this card removed (D8): a moved one is cited at `lines_test.go`, a removed one dropped; the inventory's verdicts and preamble stay.
   The `#!/bin/sh` stub `lym` row cites `envfile_integration_test.go`, which card 13 deletes, so it cites `hookcmd_integration_test.go` alone.

The bar: the package ends below 18657 test lines and below 213 top-level tests, counting what cards 10 to 13 add and delete.

**ImpactSummary:** Test-only across `claudeengine`'s `_test.go` files and testdata, plus inventory wording; production code is untouched.
