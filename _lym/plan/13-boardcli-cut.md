# Card 13 — boardcli-cut

**Custom:**
- `internal/boardcli#`
- `.scratch/test-cut-figures.md`

**After:**
- `1-boardengine-hold-judgement`
- `10-boardcli-run-settings-rule`
- `12-boardcli-intake-flow`

**Intent:** The one deletion card of `internal/boardcli`, as the parent's added decisions order, plus D5's cut of `TestCLI` and `TestTriageStart`.
The type is `Custom` because the members it deletes are named by the redundancy report at run time, across the package's internal and external test files.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/boardcli -out .scratch/test-redundancy-test-cut-board-creel-slack.md`.
   The package holds no tier2 test, so the tags stop at tier1.
   The stderr line `redundancy: ./internal/boardcli (<n> tests)` and the report's candidate list are the evidence.
2. Cut `TestCLI` to CLI-owned steps (D5): output shapes, exit codes, warnings, board-path resolution and one refusal per family to prove the wiring.
   Steps that repeat an `internal/boardengine` refusal go (D6), and so do the run-settings refusal rows of `stepRunSettings`, `stepAccount`, `stepProjectRunSettings` and `stepProfiles` that `TestJudgeRunSettingsCaller` now holds, each keeping one refusal per family.
3. Cut `TestTriageStart` to one refusal and the start (D5): keep `AStartWritesTheRecordAndNamesTheNotesLeftOut` and one refusal subtest; the others go, their refusals being the board's triage guard's, which `internal/boardengine` tests.
4. Delete every other test the report lists as removable whose rule a kept row or flow holds; `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt` and `TestListedAccountCells` stay (D5),
   and a test that broke before or guards lost data or corrupt records or run state keeps a row (D6).
5. Delete the helpers, step functions and `export_test.go` members nothing uses afterwards.
6. Run the report again with the same command and confirm no kept test lost its only holder.
   When it shows a rule with no holder left, restore the deleted step or test, or add the rule as a row of a kept table or flow, before this card's commit, and run the report again.

Record under `## Rule map` in `.scratch/test-cut-figures.md` each deleted top-level test, `TestCLI` step and row, and `TestTriageStart` subtest, under the family whose row or flow holds its rule, and write those rule-map lines into this card's commit message body.
No production code changes.

**ImpactSummary:** Test-only over `internal/boardcli`: `TestCLI` and `TestTriageStart` shrink to their CLI-owned steps and report-listed narrow tests go; production code stays as it is.
