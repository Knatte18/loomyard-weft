---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:41
    summary: The goal asks for the whole cmd/lym tier1 run under 4096 MB, or measured figures if it is not; the change gives only a per-test estimate, and the cross-compile's concurrent links under the farm's -p=16 go unmeasured.
    fix: "Run `lym gate test ./cmd/lym --tier 1` on the farm, where tier1 runs with GOFLAGS -p=16, and replace the estimate paragraph in `_lym/landing/summary.md` (the one opening \"No run of the whole package was made after the change\") with the run's outcome and log path. If the guard kills it, report the guard's measured split (binary, children, by executable), as the goal asks. The per-test child figure comes from getrusage, which reports the largest single child, so it cannot show several links running at once. If the farm run shows `go build ./...` children stacking, add `-p=1` (or a small fixed value as a named constant) to the build arguments at `cmd/lym/crosscompile_test.go:58`. Unverified: how many links `go build ./...` runs at once at -p=16; the farm run is what settles it."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: cmd/lym/crosscompile_test.go:53
    summary: The comment calls DWARF the largest share of a link's memory, but the commit's own figures (789 MB to 629 MB) put DWARF at about a fifth of it.
    fix: "Rewrite the comment at `cmd/lym/crosscompile_test.go:53` so it does not claim DWARF is the largest share, for example: `The binaries are discarded, so the links write no DWARF, which lowers each link's peak.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: "git log 47e0dc31164575cb9ee904585b8c28e2205cfba0..HEAD"
    summary: The record asks to fix the memory kill of the cmd/lym tier1 binary, and no commit in the range carries a Root-Cause trailer.
    fix: "Add a new commit (never an amend) whose message carries `Root-Cause:` naming the defect the diff removes: the test-only code guard's whole-module SSA load peaking above 2 GB and keeping that heap after the test, overlapping the cross-compile's link in the same test binary."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:21
    summary: The goal asks which of five candidate tests run the Go linker; the change description accounts for the cross-compile and lymbin.Build but not tierpurity_test.go, spawnobservability_test.go and treesitterlink_integration_test.go.
    fix: "Add one bullet under `## What holds the memory` in `_lym/landing/summary.md` saying `tierpurity_test.go` and `spawnobservability_test.go` hold tier0 source scans that spawn nothing, and `treesitterlink_integration_test.go` runs `go list` only, so none of the three runs the linker."
---

### [MEDIUM] Whole-run memory under the farm's settings is neither measured nor reported

**Location:** `_lym/landing/summary.md:41`
**Issue:** The board entry's Design asks to bring the `cmd/lym` tier1 run under the farm limit, and to report measured figures if the test-side bound does not.
The change description says no whole-package run was made, and offers an estimate of about 3.0 GB built from single-test runs.
A local `lym gate test ./cmd/lym --tier 1` run by this review passed with the memory guard at 4096 MB (log `_bolt/.lym/gate/runs/20261214T152633Z-tier1-3989994.log`).
That run used GOFLAGS `-p=4`, and the killed farm runs used `-p=16` (header of `20261214T113545Z-tier1-2645478.log`).
`TestCrossCompileLinux` inherits that GOFLAGS through `os.Environ()` (`cmd/lym/crosscompile_test.go:60`) and links all 14 main packages of the module.
The "largest child" figure in the commit message cannot show links running at the same time.
So the goal is not shown met on the farm, and the figures it asks for in that case are not given.

### [LOW] Comment overstates DWARF's share of link memory

**Location:** `cmd/lym/crosscompile_test.go:53`
**Issue:** The comment reads "the links write no DWARF, the largest share of a link's memory".
The commit message measures the largest link at 789 MB with DWARF and 629 MB without, so DWARF is about 20% of the peak, not its largest share.
`-ldflags=-w` still compiles and links every main package, so the test still checks what its doc comment says.

### [LOW] No Root-Cause trailer on the range's commit

**Location:** `git log 47e0dc31164575cb9ee904585b8c28e2205cfba0..HEAD`
**Issue:** The answer key is a decision record alone, and it asks to end a defect: the tier1 binary killed at 4168-4209 MB.
Commit `fd5d633` explains the causes in its body, but it carries no `Root-Cause:` trailer, which the rubric requires.

### [LOW] Three linker candidates go unreported

**Location:** `_lym/landing/summary.md:21`
**Issue:** The Design names five unverified candidates for tests that run the linker.
The change description settles `TestCrossCompileLinux` and the `lymbin.Build` in `main_integration_test.go`.
It says nothing of the other three.
They run no linker: `tierpurity_test.go:112` and `spawnobservability_test.go:117` are tier0 scans, and `treesitterlink_integration_test.go:45` runs `go list`.

## Rejected

- code-affected-set F1 (the GC-target comment leaves out the load on parallel tests): the comment says the setting changes how often the collector runs, and that process-wide effect is the load in question. `PATTERN-test-speed`'s parallel rule defines process-global state as env, cwd or a shared fixture, so it is not breached.
- Severity of code-affected-set F2 lowered from MEDIUM to LOW (kept as F3): a missing trailer changes no behaviour, and the commit body already names the causes.

## Holistic notes

- `heavyMemoryTurn` separates the two peaks it is meant to separate.
  Both tests lock after `t.Parallel`.
  The cross-compile unlocks by `defer`, and the guard unlocks in a `t.Cleanup` that runs after its frame is gone, following `FreeOSMemory`.
  `t.Fatalf` on either path still unlocks.
  The local log shows the cross-compile taking the turn first, with the guard's 9.6 s including its wait.
- The `lym` binary that `TestBinary_RunsFabricVerbsWithTheSeamsInstalled` runs is first built by the serial `TestRootHookWritesTraceFileOnNonZeroExit` (`main_integration_test.go:89-90`), before parallel tests resume, so in an unfiltered run that link overlaps no parallel test.
- No other GC setting exists in the binary. Under `GOGC=off`, the guard restores -1.
