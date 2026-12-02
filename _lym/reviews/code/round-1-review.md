---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/originreconcile_integration_test.go:733
    summary: A test outside fabric still asserts the text of the run-scope no-pair error, which the diff rewords and now returns as a *fabriccore.Refusal; D8 asks such a test to assert the error type instead.
    fix: "In internal/boardengine/originreconcile_integration_test.go at line 733, replace `if err == nil || !strings.Contains(err.Error(), \"no pair worktree\")` with `var refusal *fabriccore.Refusal` followed by `if !errors.As(err, &refusal)`, and change the message to `ReconcileOrigin() without the option error = %v; want a *fabriccore.Refusal`. Add the imports \"errors\" and \"github.com/Knatte18/loomyard/internal/fabriccore\" to the file's import block; neither is imported there now, and fabriccore is already imported by tests outside fabric, such as internal/shedengine/replayfinalize_integration_test.go. Keep the strings import, which the file uses elsewhere."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/originreconcile.go#originTargets
    summary: The engine folds an unreadable detach marker into no marker, so the choice that such a worktree is left out of the reconcile, and does not fail it, is still made in the engine against D5's no-engine-decision criterion.
    fix: "In internal/fabriccore/origintargets.go add to OriginTargetFacts a field `UnreadMarkers map[string]bool`, keyed by the listed path of a detached code worktree whose detach marker could not be read, with a doc line saying so, and narrow the DetachedBranches doc to \"empty when no marker stands\". In ChooseOriginTargets, skip an entry with `f.UnreadMarkers[entry.Path]` together with its records branch, and state in the function's doc that a detached worktree whose marker cannot be read is left out, so it fails no reconcile. In internal/fabricengine/originreconcile.go originTargets, keep the logger.Warn call, set `facts.UnreadMarkers[entry.Path] = true` on a markedWorktree error instead of writing an empty branch, initialise the map beside DetachedBranches, and drop the doc sentence that says the engine reads such a marker as no marker. Add one row to TestChooseOriginTargets in internal/fabriccore/origintargets_test.go: hub(nil) with UnreadMarkers {\"/hub/b\": true}, expecting the same choice as the UnmarkedDetachedPairIsLeftOutWithItsRecords row."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/fabriccore/health_test.go#TestJudgeWarpJunctions
    summary: TestJudgeWarpJunctions is a new narrow top-level test of a thin wrapper whose config-load and missing-junction rows repeat the cases TestJudgeJunctionsHealth already drives.
    fix: "In internal/fabriccore/health_test.go, move the body of TestJudgeWarpJunctions into TestJudgeJunctionsHealth as a subtest `t.Run(\"WarpVerdict\", ...)` that keeps its four rows and its t.Parallel calls, and delete the TestJudgeWarpJunctions function. Keep TestJudgeJunctionsHealth's existing assertions on HealthReason.Cause, which the wrapper's rows do not check."
---

The diff moves every rule site the board entry names into `internal/fabriccore`, and the engine now reads facts and runs the answers.
The correctness lens ran each changed branch against the base code and found the same verdicts throughout.
The differences are only in when and how often git runs, which D8 allows:
the marker read now also reads the committed marker, the sibling census reads links at every sibling's own anchor, and the warp binding reads the Bolt record when origin fails.
No exported name or signature of `internal/fabricengine` changes, and `internal/fabriccli` is untouched, so D9 holds.
`internal/fabriccore` still imports only the standard library and `internal/fabriclayout`.
The no-pair refusal now classes as `OutcomeRefused` in the takeover's drop-local runner instead of `OutcomeFailed`.
`lastFailed` treats both classes alike, so the takeover stops and returns the same error.
The change description's claims match the diff, and its `two-way` door holds: the diff changes no record format, config meaning or outward push.

### [LOW] The no-pair refusal is still asserted by its text outside fabric

**Location:** `internal/boardengine/originreconcile_integration_test.go:733`

**Issue:** The diff drops the `fabricengine:` prefix from the run-scope no-pair error, adds a way forward, and returns it as a `*fabriccore.Refusal`.
The test still passes because the substring survives, but D8 asks a test outside fabric that asserts fabric's message text to assert the error type instead.
The error now has a type to assert, which it lacked before.

### [LOW] An unreadable detach marker is still judged in the engine

**Location:** `internal/fabricengine/originreconcile.go#originTargets`

**Issue:** `originTargets` logs a `markedWorktree` failure and writes an empty branch into `DetachedBranches`.
That decides in the engine that such a worktree is left out rather than failing the reconcile, and the core cannot tell an unreadable marker from an absent one.
The diff's other censuses carry the failure as a fact for the core to judge (`SiblingFacts.AnchorError`, `WarpBindingFacts.OriginError`), and D5's acceptance criterion says no engine file decides origin target selection.

### [LOW] TestJudgeWarpJunctions is a narrow test beside TestJudgeJunctionsHealth

**Location:** `internal/fabriccore/health_test.go#TestJudgeWarpJunctions`

**Issue:** `JudgeWarpJunctions` wraps `JudgeJunctionsHealth` and adds the `warp ` prefix and the healthy flag.
Its new top-level test re-drives the config-load and missing-junction cases that `TestJudgeJunctionsHealth` already covers.
The repository keeps few broad tests, so one test of the junction verdict should hold both.

## Rejected

- code-scope finding 2: the absent records worktree in `siblingDirtOutsideRecords` (`internal/fabricengine/remove.go`). An absent worktree has no status to read, so the empty dirt list is the read fact itself. The refusal built on it, and the pathspec that scopes it, are the core's, and the change description names this choice openly.
- code-tests finding 1: no engine test of `settleUnansweredSeedPush` (`internal/fabricengine/destroy.go`). The diff moves this behaviour without adding to it or fixing it, and it had no engine test at the base either. The rubric's missing-test bullet covers only behaviour the diff adds or fixes, and the core rows in `TestJudgeUnansweredSeedPush` now pin every verdict, the lost-lease flag included.
- code-affected-set finding 1's severity: lowered from MEDIUM to LOW. D8 lets an error's wording change, and the assertion still holds, so nothing breaks while it waits.
