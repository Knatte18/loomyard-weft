```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against the surrounding code and the sets each finding had to cover.

Sets left unchecked:
- F6: I did not compare every folded test's old assertions with the test that now holds them. I checked the figures file's lines, the VerifyGate and CleanGate fold, and the two resume-write tests.
- F4: not rerun. The fixer's `comm` over all six packages is already in context.
- F2, F10: not rerun.

Findings:

1. LOW. `_lym/landing/test-cut-figures.md`, the line "`TestRun_ResumeWritesRunningBeforeCallingTheProducer`, `TestRun_AlreadyRunningStateWritesNothingExtra`: the rows of `TestResumeWriteDue`", and the F6 trailer commit.
   - This is the same defect as F5, left in place: a pure table is named as the holder of tests that drove `Run` and read the status during the producer call.
   - At `1775c4d8e` the first test asserted that, over a paused, blocked or failed seed, the status during the call is `running`, with `Error` and `Activity.Wait` empty, the same row and no new history entry.
   - `TestResumeWriteDue` only calls `resumeWriteDue`.
   - The one kept read during a call is `run_commitstatus_test.go:133-154`, which starts from `commonSeed("")`, not a halted state. A grep of `internal/shedengine/*_test.go` for `duringCall`, `callbackProducer{` and `Activity.Wait` finds no other such read.
   - No trailer on the new commit declares this removal.
   - The second test's "no extra write" observation (`Activity` unchanged during the call) has the same gap.

2. LOW. `internal/shedengine/goto_test.go`, `TestGotoAdmitted`.
   - It is a rule table new on this branch and still has no doc comment, although F8's summary says "the new rule tables have no doc comment". F8's `fix` listed only the `TestDecide*`, `TestResume*`, `TestJudgeSnapshot` and `TestStepRefusal` names.
   - The script over added `func Test` lines also shows `TestEveryEntry_Construction` and `TestResolveGateSpec` in `shedrecipe` without one. Those are construction and vocabulary tables, outside F8's three packages.

Checked with nothing to report:
- F8 headers: no new test file in the six packages lacks one.
- F9: every `const` block added on this branch now has an introductory comment. The one uncommented block, `sheddriver/driverules.go:228`, is not among the added ones.
- F1: no other rule table in the six packages hand-builds another module's struct. The one grep hit is in `landingshed`, outside this change.

Tool calls (5):
1. A script over test files added or changed since `1775c4d8e`, for headers and doc comments; context held only the files the review named.
2. A grep for `const` blocks and hand-built module values across all six packages; context held only some rule files.
3. The bodies of the two resume-write tests at `1775c4d8e`, and a grep for kept `StateRunning` assertions; context had neither.
4. The fold commit's diff of the VerifyGate and CleanGate assertions; context showed only its trailers and subtest names.
5. A grep for status reads during a producer call, plus the surrounding `run_commitstatus_test.go` test; context had neither.

No throwaway repository was created.
