# Card 6 — drift-cut

**Edit:**
- `internal/driftengine#`

**Uses:**
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**After:**
- `2-drift-rig`
- `3-drift-step-rules`
- `4-drift-verify-table`
- `5-drift-capture-compare-flows`

**Intent:**
Cut `internal/driftengine`'s narrow tests from the redundancy report, one card for the package (the parent's and the arbiter's recorded deletion decisions).

1. Work from the before-cut report card 2 took at `.scratch/test-redundancy-test-cut-cli-misc.md`, before any test of the package was deleted; its stderr line and the package's candidate list are the evidence, and the file is not committed.
   When card 2's command failed or was refused, the card deletes by D5's criteria alone.
2. A listed test is a candidate only.
   Delete it when D5's Deleted criteria hold: a kept row or flow (`TestStepRules`, `TestCheckDirs`, `TestDriftVerify`, the four producer flows, `TestRunCapture`, `TestRunCompare`) asserts the same outcome over a case that reaches the same branch;
   or it re-checks a lower package's answer, such as `internal/gateslot`'s dir resolution or slot semantics;
   or it pins static wording; or it exists for one past finding with no kept break.
   Otherwise its case becomes a row of the kept test of its rule.
   The package's pure-rule tests stay as tables, their narrow siblings folding in: `TestDiffCaptures`, `TestVolatile`, `TestParseExpectation`, `TestExpectationCover` and `TestVerdict` (D2's already-pure clause).
   `TestJudgeAskLine` carries `//testtiming:keep`; it is judged like any other and folds only where the target's one keep reason names what it pins (D5).
   No test of the package is cited by a `pattern/` background, `PATTERN.md`, a `contracts/` file or `doc.go`, so the Kept list names none here.
   The four producer flows D4 asks for are the existing `TestDriftBaseline`, `TestDriftAwait`, `TestDriftExpect` and `TestJudgementGate`, kept under their names with the cases they hold.
   `TestJudgementGate` builds its own `Deps` today: this card makes it take them from the rig's `newJudgeFixture`, since the gate reads only the judge request and the judgement file under `Deps.Paths`.
3. Fold the rig's side-by-side duplicates card 2 placed into one helper each, the callers moved onto it: one tree writer for flat and nested maps, one file writer, one file reader and one records-commit counter.
   Delete every helper, fixture and export-for-test nothing reads after the cut (D5).
4. The change description's `internal/driftengine` list names, per deleted test, those cards 4 and 5 deleted included, the row or flow now holding its rule, or names it as a wording pin, a lower package's answer, or a past finding with no kept break.
5. File the board note the record's notes ask for, in the `test-cut` project, with `lym board`: `internal/driftcli`'s integration tests repeat the engine's capture and compare cases, which the engine's flows now hold.
   It is a note, never a task, and promotes nothing.

No comment, `doc.go` or `pattern/*.md` background names a test, file or helper of the package (D8), so no text edit is expected; one the deletions make stale is updated.
No test of the package's external `driftengine_test` files is cut; the **Edit:** target does not cover them.
The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting `TestStepRules`.

Line budget (D1): cards 2 to 5 are estimated to add a net 120 lines, `TestStepRules` and the rig's headers.
This card removes at least 300.
Its largest candidates are `TestSealAndBaseline` (189 lines), `TestSeatTables` (183) and `TestCheckMainCapture` (77), each still judged by step 2, beside the duplicate folds of step 3.
Kept by name: `TestDriftVerify`, `TestRunCapture`, `TestRunCompare`, `TestStepRules`, `TestCheckDirs`, the four producer flows and the pure-rule tables of step 2.
When the deletions D5 allows do not reach the before figure, the card reports the measured lines and deletes no kept test.

**ImpactSummary:** Test-only across `internal/driftengine`'s `_test.go` files, plus one board note; production code is untouched.
