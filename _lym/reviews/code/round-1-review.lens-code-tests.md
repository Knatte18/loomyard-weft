```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, the test that pins it, plus narrow or redundant tests.

**Critical behaviours and the tests that pin them**
- **Roles that may parent a run keep the run-parent block.** `parentdirective.Directive` still renders it. Pinned by `TestAsk_LeavesOutOnlyTheRunParentBlock`, which checks that `Directive` contains the run-parent line, and by the `RunParent` row of the `ParentForm` loop in `TestSeatPrompts_ValuesPromptsAndSpecs` (`internal/seatengine/prompt_test.go:82`). Covered.
- **A seat table's `ParentForm` picks the lead's directive.** Pinned by the `forms` loop in `TestSeatPrompts_ValuesPromptsAndSpecs` (`prompt_test.go:75-97`). Covered.
- **The darn writer's bug and sealed-expectation passages render only when their inputs are set.** Pinned by `TestDarnSpec`'s default row (`wantNotInPrompt` holds both headings) and its new row (`internal/darnengine/spec_test.go:679-694`). Covered.
- **The loomcli wiring that sets `BugEntry` from the `bug` label and `ExpectationSealed` from the file's presence.** No test. This is not critical by the rubric: the red-first gate and the drift gate read the label and the expectation themselves, so a missing passage lands no wrong code. No finding.
- **`includeGitInstructions` is false in every run session's settings.** Pinned by `TestBuildSettings_MatchesGolden` (all 16 golden combinations) and by the new assertion in `TestPrepare_AdvisorAndContextCapReachSettings`. Covered, twice (see finding 2).
- **The judge and gate fixer PATTERN directives point at `PATTERN.md` instead of inlining it; the other roles still inline it.** Pinned by the `inlines` column of `TestDirective_PerRole` (`internal/pattern/pattern_test.go:60-145`) and by `TestBouncer_JudgeCall_PatternDirective` (`bouncer_judge_test.go:247-263`). Covered.
- **The brief rubric renders through `ReadRubric`.** Pinned by the new row in `TestLoomRubrics` (`contracts/stencils/rubric_test.go:55`). Covered.

**Findings**

1. LOW · consistency · `internal/parentdirective/parentdirective_test.go:147-180`
   - **Summary:** `TestAsk_LeavesOutOnlyTheRunParentBlock` is a narrow new top-level test whose expected value comes from the code under test.
   - **Detail:** It takes `Ask`'s expected text from `Directive`'s output (`head+"\n" != asked`, line 173), and `Directive` shares `render` with `Ask`. That is a tautological expectation under the rubric's Test economy bullet.
   - **Detail:** Its name, operator-ban and no-marker assertions repeat `TestDirective_ParentNameRendersParentAndBan` (lines 19-37) for a sibling entry point.
   - **Fix:** Fold `Ask` into a table with `TestDirective_InteractiveOmitsOnlyBan` (lines 40-63), which already pins "variant equals the plain text minus one passage". Assert `Ask`'s missing block against the literal run-parent line, and drop the derived-equality check.
   - **Evidence:** `parentdirective_test.go:19-63` and `147-180`.
2. LOW · consistency · `internal/shuttleengine/claudeengine/settings_test.go:881,938-940`
   - **Summary:** The new `includeGitInstructions` assertion in `TestPrepare_AdvisorAndContextCapReachSettings` repeats coverage that `TestBuildSettings_MatchesGolden` already has.
   - **Detail:** The golden (`settings_test.go:1190`) now carries `includeGitInstructions: false` in every one of its 16 combinations. `Prepare` writes `buildSettings`' output.
   - **Detail:** The added doc line widens the test's stated purpose beyond the advisor and the context cap, which its `testtiming:keep` note names.
   - **Fix:** Drop the assertion and its doc line; the golden test already catches the key going missing.
   - **Evidence:** the diff `021-internal-shuttleengine-claudeengine.diff` lines 49-59; the structural comparison of the golden, old against new (key added in all 16 combinations).

Tool calls:
1. `sed`/`grep` of `internal/parentdirective/parentdirective_test.go` lines 1-64 and of the settings golden test's name. My context did not hold the existing `Directive` tests, which I needed to name the merge target, or the test that reads `settings-golden.json`.

I created no throwaway repositories.
