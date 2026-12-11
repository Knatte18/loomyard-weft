---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/shedrecipe/entries_implementer.go
    summary: "The arras Weave row and the sampler Sampler-Session row end with no format step, so a run whose code review approves at once lands its writer's code unformatted, and with the gofmt check deleted nothing catches unformatted Go."
    fix: "Run the format step where the build row of each recipe ends, before the next row. In arras the Weave row ends at Webster's own verify gate (websterengine.NewVerifyGate, internal/websterengine/runlevel.go:793), which WithFormatStep does not wrap; in sampler the Sampler-Session row has no gate at all (contracts/recipes/sampler-recipe.yaml:104-107). Code-Bouncer's on_done goes to Drift-Recheck, so Code-Burler-Fix, the only wrapped gate in those recipes, runs only when the review has findings. Call env.FormatStep over env.VerifyMergeBase once the Implementer row's producer (internal/shedrecipe/entries_implementer.go) and the SamplerSession row's producer have finished their build and before they return Done, so the following Drift-Verify and review rows see the formatted tree. Unverified: whether a format commit made after Webster's run returns trips any of Webster's fix-commit checks; the change description gives that as the reason the Webster gate was left out, so place the call after Webster's run has fully ended. Then correct the change description's design bullet that claims the row's own verify gate already formats the branch, which holds only for the darn and hardener recipes."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sourceformat/step.go#Step.Run
    summary: "A failure after Format rewrote files leaves them uncommitted, so the wrapped gate's clean-tree check fails the arrival on the formatter's own edits and hands them to the agent, against the rule that formatting never fails the gate."
    fix: "In Step.Run, when headTree fails, when repo.StageAndCommit returns an error, or when it returns committed=false although outcome.Rewritten is non-empty, write each rewritten file's original bytes back before returning, so the step leaves the tree as it found it. Format already holds those bytes in its local before map; return them to Step.Run, for example as an unexported field or a second return value of an internal helper that Format wraps, rather than re-reading git. Log the committed=false case at Warn with the file count, since today it returns silently. Keep the returned error so WithFormatStep still logs it."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/loomcli/fmtverb.go#formatStepOf
    summary: "A skipped or failed language reaches only logger.Warn; formatStepOf throws the Report away, so the skip is never said in the row's output as the goal asks."
    fix: "Return the step's notes from formatStepOf (change shedrecipe.Env.FormatStep to func(base string) ([]string, error) and WithFormatStep's format parameter to match), and in loomshed.WithFormatStep put the notes into the row's output at that arrival. Unverified: which channel the row's output offers a passing gate; shuttleengine.GateResult was not read. If GateResult carries no informational field that leaves Passed untouched, use the row's notice seam the wiring already hands rows (Env.NotifyParent in internal/loomcli/wiring.go) or add one such field. Never turn a note into a failing finding."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/sourceformat/format.go#Format
    summary: "The go-format kind rewrites changed Go files under testdata directories, which the deleted gofmt check exempted as fixtures; a fixture's bytes are test data, so rewriting it can change behaviour, and the green carry then passes the formatted tree without running the test that reads it."
    fix: "In Format, pass over a file of the go-format kind whose slash path has a testdata element, as the deleted internal/testkit/gofmt_test.go did, and keep that rule inside the go-format kind's code (for example a skip predicate field on the formatter struct that only the go-format entry sets), so no other kind is affected. Add a row to TestFormat in internal/sourceformat/format_test.go with a misformatted testdata/a.go that stays as it is and is not reported rewritten."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/green.go#formattedCarries
    summary: "A carried pass is never a run on the tree, so Finalize's exact-tree gate key runs every tier again on a tree that formatting alone changed, while the goal says such a tree keeps its green result with no tier run again."
    fix: "The parent rules between two choices. Accept the gap: Finalize keeps standing only on a pass run on its own tree, and the change description says so as a departure from the goal. Or build the carry for Finalize: let formattedCarries keep RanOnTree from the entry it copies, so gatecore's exact-tree rule takes a pass carried over a format commit, and add that case to the green_test row that today asserts the exact-tree lookup finds nothing."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/testkit/gofmt_test.go
    summary: "The Loosened-Check trailer of commit 62283f4813bc for the removed TestGofmt_ModuleFilesAreFormatted gives a reasoned cause and no measured one."
    fix: "Leave the removal in place, since the goal asks that the gate never check formatting, and defer this finding to the run's parent: no figure the branch holds names a measured cause for the removal."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1620
    summary: "The fmt verb passage still names a row with no formatter as a refusal cause, while the Python, C# and TypeScript rows now have formatters that the verb refuses as having no in-process formatter."
    fix: "In docs/overview.md line 1620, replace the words of a row with no formatter with of a row with no in-process formatter, matching internal/loomcli/doc.go and docs/languages.md."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomshed/doc.go:56
    summary: "The loomshed package doc's verify-gate paragraph does not mention the new exported WithFormatStep, which runs the format step and commits before the verify gate at each arrival."
    fix: "Add one sentence to the verify-gate paragraph of internal/loomshed/doc.go (lines 56-63) stating that WithFormatStep wraps a verify gate so each arrival first formats the branch's changes since the merge base and commits them, and that the step's error is logged and never fails the arrival."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sourceformat/format.go#ruffProgram
    summary: "ruffTool looks only at .venv/bin/ruff, so on Windows, where a venv puts it at .venv/Scripts/ruff.exe, Python formatting is always skipped with a note that ruff is absent."
    fix: "Pick the venv's program path by runtime.GOOS in ruffTool: .venv/Scripts/ruff.exe on windows and .venv/bin/ruff elsewhere, each a named value, and name the chosen path in the absent note."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:66
    summary: "The blast radius gate names less than the diff can break: the format step rewrites and commits source files on every run's task branch, so a wrong formatter call breaks runs, not only the gate."
    fix: "In the change description's Merge danger section, set the Blast radius line to run."
---

### [BLOCKING] The arras and sampler build rows end with no format step

**Location:** internal/shedrecipe/entries_implementer.go

**Issue:** The step wraps only the shedrecipe `verify` gate (`internal/shedrecipe/entries_gate.go:306-310`).
The Implementer row builds no such gate: arras `Weave` ends at Webster's own verify gate (`internal/websterengine/runlevel.go:793`), which is not wrapped, and sampler `Sampler-Session` has no gate.
`Code-Burler-Fix`, the only wrapped gate in those recipes, runs only on review findings.
A run whose review approves at once therefore never formats, and the gofmt check that used to catch unformatted Go is deleted.
The goal asks lym to format where a row ends, before that row's gate, for every run.

### [MEDIUM] A failure after the rewrite leaves the tree dirty and fails the gate

**Location:** internal/sourceformat/step.go#Step.Run

**Issue:** `Step.Run` returns after `headTree` or `StageAndCommit` fails, or after `committed=false`, with `outcome.Rewritten` still on disk.
`WithFormatStep` logs the error and calls the gate, whose `DirtyPaths` check fails the arrival and gives the agent the formatter's edits as findings (`internal/loomshed/verifygate.go`, the dirty branch).

### [MEDIUM] Skip notes never reach the row's output

**Location:** internal/loomcli/fmtverb.go#formatStepOf

**Issue:** `formatStepOf` discards the `Report`, and `Step.Run` sends notes only to `logger.Warn`.
The goal says a missing tool skips its language and says so in the row's output; a log line in lym's log is not the row's output.

### [MEDIUM] Go fixtures under testdata are rewritten

**Location:** internal/sourceformat/format.go#Format

**Issue:** Every changed `.go` file goes through `format.Source`, testdata fixtures included.
The deleted `gofmt_test.go` exempted testdata because a fixture's bytes are data a test reads, not code whose behaviour a formatter keeps.
Rewriting one can change a test's result, and `formattedCarries` then carries the earlier pass to the rewritten tree without running that test.

### [MEDIUM] Finalize runs every tier again over a formatting-only change

**Location:** internal/gatecli/green.go#formattedCarries

**Issue:** Carried copies set `RanOnTree=false`, and Finalize's exact-tree lookup skips them (`green.go:302`), so a tree that a format commit made gets no carried pass at Finalize.
The goal makes no exception for the landing gate; the exact-tree rule predates the change, so the parent chooses.

### [MEDIUM] The Loosened-Check trailer names no measured cause

**Location:** internal/testkit/gofmt_test.go

**Issue:** Commit `62283f4813bc` removes `TestGofmt_ModuleFilesAreFormatted` with a trailer that argues why rather than measuring.
The goal asks for the removal, so the finding goes to the parent.

### [LOW] docs/overview.md still names a row with no formatter

**Location:** docs/overview.md:1620

**Issue:** The `fmt` passage lists "of a row with no formatter" as a refusal cause, which no longer matches the verb's in-process rule that `internal/loomcli/doc.go` now states.

### [LOW] The loomshed package doc omits WithFormatStep

**Location:** internal/loomshed/doc.go:56

**Issue:** The verify-gate paragraph describes the gate's steps but not the new wrapper that formats and commits before them.

### [LOW] ruff is looked up only on the POSIX venv layout

**Location:** internal/sourceformat/format.go#ruffProgram

**Issue:** `ruffProgram` is `.venv/bin/ruff`; a Windows venv holds `.venv/Scripts/ruff.exe`, so Python is never formatted there.

### [LOW] The blast radius is narrower than what the diff can break

**Location:** _lym/landing/summary.md:66

**Issue:** The step commits into every run's task branch across every language row, so a wrong formatter call breaks runs; `gate` names only the green carry.

## Rejected

- envkit `FullEnv` lacks `FormatStep` (lens:code-affected-set, finding 4): a failing test is the verify gate's to report, per the rubric's Do not flag list.
- `dotnet` from PATH (lens:code-scope, finding 4): the goal's environment rule names examples with "such as" and bars only a tool lym downloads; the .NET SDK has no per-worktree install, and the farm's `dotnet-sdk` toolchain reads the same PATH program, so this is no departure.
- The silent `committed=false` branch (lens:code-correctness, finding 2): the same path as F2, merged into it.
- Focus: a merge-base read error fails the arrival in `WithFormatStep`, but the wrapped `NewVerifyGate` already fails on that same read, so the wrapper adds no new failure.
- Focus: the dirty-worktree guard in `Step.Run` does not switch the step off in the common case, since every recipe row that carries the `verify` gate puts the `clean` gate before it (darn, arras, sampler, hardener).
- Focus: skip cases. The step lives only in the verify gate wrapper, so an agent's own `lym gate test`, the red-first gate, an overlay call and a temp checkout never reach it by design.
