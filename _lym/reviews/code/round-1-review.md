---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: consistency
    location: internal/hardencli/cli_integration_test.go:41
    summary: The doc comment says a stub tenter is first on PATH without a condition, but the test puts it there only on Linux.
    fix: "In the doc comment of `TestSandboxVerbs` in internal/hardencli/cli_integration_test.go, replace the line `// A stub tenter is first on PATH, which t.Setenv sets, so it is not parallel.` with `// On Linux a stub tenter is first on PATH, which t.Setenv sets, so the test is not parallel.`"
    origin: handler
---

### [NIT] The doc comment states the stub tenter on PATH as unconditional

**Location:** `internal/hardencli/cli_integration_test.go:41`

**Issue:** The last line of the `TestSandboxVerbs` doc comment says a stub tenter is first on PATH.
The code sets PATH and writes the stub only inside `if runtime.GOOS == "linux"` (`cli_integration_test.go:97-120`).
On any other OS there is no stub, and the reason the comment gives for the missing `t.Parallel` does not apply.
The line before it opens with "On Linux", but that sentence ends before this one, so its condition does not carry over.

## Holistic review

I judged the diff against the board entry under `## Goal` in the decision record.
The record has no `Added after Discussion` entries and no rulings.

- **Fold.**
  The deleted `TestSandboxNew_DeploysInsideTenter` built its own `hubforge.CopyHub`, pair and sandbox hub.
  Its rules now run as steps of `TestSandboxVerbs` on the hardener worktree.
  The three refusal pairs `darned`, `unseeded` and `rooted` became one pair, `other`.
  No production file changes.
- **Every rule kept, on each branch.**
  - Non-Linux: before, the tenter test skipped, and the flow checked one deploy.
    Now the flow checks one deploy with the zero confinement (`:136`).
  - Linux, tenting n/a: before, one deploy outside tenter with a stub that exits 125.
    The same check is now `:136` with `wantTenter == ""`, and the same stub is written at `:106`.
    `codeRunConfinement` returns early when the state is not on (`internal/shuttleengine/tenter.go:149-150`).
    A regression that reached tenter would hit the refusing stub and fail the step, so the check can still fail for the reason it names.
  - Linux, kernel enforces: the old refusal check (non-zero exit, "tenter refused the start", no deploy) is the subtest at `:109-117`.
    The old success check (one deploy inside the stub's path) is `:136` with `wantTenter == tenterPath`.
- **State carried between steps.**
  A refused `new` removes its container and writes no hub-list entry (`internal/hardenshed/sandbox.go:83-88`, `:109`), so the later `list` count of two and the `clear` check of no hub still hold.
  The `other` worktree's sandbox root sits under its own anchor, so the hardener's `clear` and `new` do not reach it.
  The no-seed and darn halves each run all three verbs before the next state is written, and a failure in that step ends the flow.
  `HardenReapDeps` reads no tenting state, so turning tenting on does not change what the `clear` step checks.
- **Parallelism.**
  `t.Setenv` is called in the test, and neither the test nor a subtest calls `t.Parallel`.
  The package holds no other top-level test.
  PATTERN-test-speed's "Tests run in parallel" asks for a comment naming the state; `:41` names it, apart from F1.
- **Test count and economy.**
  The count goes from 2 top-level tests and 6 subtests to 1 and 7, a total of 8 both ways, so it does not rise.
  The new subtest is the old inline refusal check of the deleted test.
- **Measure.**
  The change description gives processes 426 → 279, git calls 425 → 278 and top-level tests 2 → 1.
  The before figures match the package's tier2 baseline in `lym gate report`'s `package_costs` (processes 426, git calls 425).
  I could not see the after figure from this machine's records, since the Measure section takes it from a farm run.
  The description says that the farm host does not enforce tenter's grants, so the refusing step did not run there and is left to check by hand.
  The drop is large, so the "say so if the fold sheds little" clause does not apply.
- **Commit message.**
  The message describes the diff accurately.
  It carries no figures; the Measure section asks for them in the change description, which has them.
  No trailer is needed: nothing is loosened, and no pattern departure is made.
- **Merge danger.**
  `two-way` and `tests` fit a change to one test file.
- **Comments.**
  The new comments at `:37-41`, `:63`, `:69`, `:95`, `:105`, `:252`, `:278` and `:286` match the code, apart from F1.
  The `testmain_test.go` package comment is not in the diff, and what it says still holds.

## Rejected

- None of the three lens forks raised a finding, so there is nothing to reject.
