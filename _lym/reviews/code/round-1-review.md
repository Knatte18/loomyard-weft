---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: "lens:code-scope"
    location: "internal/rewritecli/cli.go#check"
    summary: "check stores a peak only for a block that passes, while the board entry has it store the peak of a finished block and exempts only one whose peak reads zero."
    fix: "Leave the code in place and defer this to the run's parent, who chooses. Choice 1: accept the narrowing with a ruling that only a block that passes is measured. Choice 2: store the peak of a failing block too, in check in internal/rewritecli/cli.go. Dropping `len(verdict.Reasons) > 0` alone is not enough for choice 2: Verdict does not say which reason failed, so the peak of a worker that ran on another model would be filed under the block's model. Verdict in internal/rewriteengine/check.go would need a field that says the worker ran on the block's model and effort throughout, set in checkTranscript, and the guard would test that field."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: "The blast radius says rewrite, but the diff also changes the edit directive that the opening prompt of every spawned role renders, on both engines."
    fix: "Change the line to `**Blast radius:** agents`."
  - id: F3
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: "internal/rewriteengine/rate.go#StorePeak"
    summary: "When measurements.json cannot be read or written, check reports a passing block as a bare error, and neither check nor divide names the file to remove."
    fix: "In internal/rewriteengine/rate.go, wrap a non-nil error of ReadMeasurements as `read the measurements in <file>: %w`, and a non-nil error of StorePeak as `the block passes, but its peak could not be stored in <file>: %w`, with file as the path. Add the fmt import. Return nil unchanged when there is no error. Add no test."
  - id: F4
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "contracts/stencils/shed/shed-template-driver.md:54"
    summary: "The driver may wait by `wait <pid>` in the shell that launched the loop, which needs a launch with `&`, and the edit directive the same prompt renders now forbids that launch by name."
    fix: "Replace the sentence with: Wait for the job's own exit, as your shell tool reports it. Keep the next sentence on never matching command lines. Unverified: how a Codex session's shell tool reports the exit of a background job, which no text read in this repository states."
  - id: F5
    severity: NIT
    class: design
    origin: "lens:code-correctness"
    location: "internal/rewritecli/cli.go#divideCommand"
    summary: "--rate NaN and --rate +Inf pass the check, and since the rate is now in the output, which JSON cannot encode, divide stores a plan and prints an empty line with exit code 0."
    fix: "In divideCommand's RunE, extend the condition to `round.Target <= rewriteengine.StartTokens || rate < 0 || math.IsNaN(rate) || math.IsInf(rate, 0)`, import math, and let the message say that --rate must be a finite number not below 0. Add no test."
  - id: F6
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: "docs/overview.md:365"
    summary: "The package-tree line of internal/rewriteengine lists what the package holds without the measurements and the rate this diff adds."
    fix: "Change the end of the list to: the comment readers per language, the check of a finished block, and the measurements of finished blocks with the rate taken from them)."
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: "internal/rewriteengine/rate.go#MeasuredRate"
    summary: "The doc comment of MeasuredRate names another symbol, DefaultRate, which scribe:code-quality rules out in a docstring."
    fix: "Replace its last line with: With no block that counts, the rate is the default one and the number is zero."
---

The diff builds every point of the board entry and all four lead decisions, with one narrowing (F1).
This round ran the tests of `internal/rewriteengine` in tier 0 and `TestRewriteFilesDividesAndChecks` in tier 1, and all pass.

### [MEDIUM] Only a passing block is measured

**Location:** `internal/rewritecli/cli.go`, `check`

**Issue:** The guard returns before `StorePeak` when the verdict holds any reason.
The entry says "`check` stores the measured peak of a finished block" and exempts only a block whose peak reads zero.
A block that passed and later fails a check therefore keeps its earlier measurement.
The change description gives a sound reason: a worker that crashed or ran on another model says nothing about the cost.
But a block can also fail for a reason that leaves its peak valid, such as a changed line of code, and that peak is lost.
The narrowing is stated as a design decision, not as a departure, so the parent should settle it.

### [LOW] The blast radius leaves out the edit directive

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** `internal/editdirective` renders the changed text into the opening prompt of every spawned role.
A wrong exception there affects all of them, not only a rewrite.

### [LOW] A failed store hides that the block passed

**Location:** `internal/rewriteengine/rate.go`, `StorePeak` and `ReadMeasurements`

**Issue:** `check` returns the verdict beside the store's error, and the command prints the error alone.
The decode error of `internal/state` names no path, so a malformed file blocks `check` of passing blocks and `divide` without `--rate`,
with no hint of which file is at fault.
Writes are atomic, so this is unlikely.

### [LOW] The driver's `wait <pid>` contradicts the directive

**Location:** `contracts/stencils/shed/shed-template-driver.md:54`

**Issue:** `wait <pid>` works only on a child of the same shell, which means a launch with `&`.
The directive now says "never with `&`, `nohup` or `setsid`", and the same prompt renders both.
The change description names this driver as a reason the exception covers every role.
The older blanket ban already clashed with the line.

### [NIT] A rate that is no finite number loses the output

**Location:** `internal/rewritecli/cli.go`, `divideCommand`

**Issue:** `rate < 0` is false for NaN and +Inf, and `output.Ok` drops the marshal error.
This follows from the code; it was not run.

### [NIT] The package tree misses the measurements

**Location:** `docs/overview.md:365`

**Issue:** The module entry further down and `doc.go` were updated, this line was not.

### [NIT] A docstring names another symbol

**Location:** `internal/rewriteengine/rate.go`, `MeasuredRate`

**Issue:** `scribe:code-quality` allows a docstring to name only the symbol itself, its signature, a type's members
and standard-library names or contracts.

## Focus entries

- **Peak stored only for a passing block:** a departure from the entry, F1. A later failing check leaves the earlier measurement.
- **Several workers, or a round divided again:** the last started worker's peak is stored under the block's model, effort and bytes.
  A new check of the same plan's block replaces the measurement.
  After a new plan the old block cannot be checked, and an equally named one gets its own entry. No defect.
- **High side and small blocks:** the highest rate and the cutoff at twice the start cost match the entry's words.
  Measurements last as long as the worktree's `.lym`, so one costly block keeps later blocks small; the change description says so and names `--rate`.
  Plans without `bytes` are skipped. Bytes are measured when the plan is made, also on files already rewritten, which is what that plan's worker read.
- **`--rate` 0:** the help and the three sources agree with the code, apart from F5.
- **The background exception:** the coordinator gets the directive, since `sampler-template-agent.md` renders it.
  The gate fixers and the weaver keep their stricter ban. The driver's text clashes, F4.
- **The coordinator's steps:** they can be carried out as written and match the four lead decisions.
- **The tests:** the integration test covers storing, a failing check that stores nothing and a measurement that outlives `divide`, and its comment matches the figures.
  Neither test covers a zero peak or a replaced measurement.
  A break there costs a badly sized block, which is not critical under the test-economy rule, so no test is asked for.

## Rejected

- The first area may hold a block that can never pass its check, which would hold back the other leads: the added decision asks for exactly this condition.
- A block just above the cutoff with few bytes gives a very high rate: the entry sets the rule by the share of the start cost and asks to lean high.
- The Codex directive does not say how a call stays in the background: the change description already lists background leads on Codex as unproven and to be checked by hand, and no text read here documents the behaviour.
- The door should be one-way because the plan gains a key: the file is a machine-local cache, readers tolerate unknown keys, and a revert undoes the effect.
