```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I looked for whatever outside its own lines calls, reads, asserts or describes it.

**Per change: the affected set and whether it is covered**

1. **`go build` gains `-ldflags=-w` in `TestCrossCompileLinux`** (`cmd/lym/crosscompile_test.go:58`)
   - The `//lym:watch` and `//lym:only` markers, the file header and the test's doc comment describe what the test checks, not which flags it uses. They stay correct: every main package is still compiled and linked; only DWARF is left out. Covered.
   - Docs that name the test: `docs/benchmarks/test-suite-timing.md:161,209,304`, `docs/benchmarks/test-redundancy.md:43` ("spawns"), and the two speed studies under `docs/research/speed/` (`tier1-test-revision-2026-11-06/report.md:241,435,438`, `test-speed-deep-analysis-2026-12-10/report.md:480`). They are measurement reports or describe the test only as spawning a build, and the prose rule exempts measurement reports. Nothing goes stale.
   - No other test or fixture asserts the build's command line. Covered.
2. **New package-level `heavyMemoryTurn` mutex** (`cmd/lym/memoryturn_test.go`)
   - Its only users are the two tests in the diff; a grep found no other reference. Covered.
   - Rule documents: `PATTERN-test-speed`'s "Tests run in parallel" section (`pattern/PATTERN-test-speed.md:255-258`) and `PATTERN-test-isolation` (`pattern/PATTERN-test-isolation.md:242-246`). Both tests keep `t.Parallel`, and a mutex shared only by those two tests is not env, cwd or a shared fixture. Covered.
3. **Process-wide `debug.SetGCPercent` and `debug.FreeOSMemory` in `TestTestOnlyCode_…`** (`cmd/lym/testonlycode_linux_test.go:97-102`)
   - No other GC setting exists in this test binary: no `SetGCPercent`, `GOGC`, `GOMEMLIMIT` or `SetMemoryLimit` in `cmd/lym`. The other `runtime/debug` importers (`internal/buildvcs`, `internal/shedverbs/loop.go`, `tools/deploy`) are other binaries. Covered.
   - Rule document: `PATTERN-test-speed.md:257`. See finding F1.
   - `pattern/PATTERN-test-only-code.md` says nothing about the guard's memory, timing or parallelism. Covered.
4. **Commit message `fd5d633`**
   - It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. See finding F2.
   - Loosened checks: no assertion, floor (`testOnlyCodeMinFunctions`) or allowlist changed, and `-ldflags=-w` removes no check. Covered.
5. **Declared PATTERN changes**
   - The directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file. Covered.
6. **Tooling names in the change description**
   - `_lym/landing/summary.md` names `gate.memory_quit_mb`, "tier1" and the "test farm". This repository is loomyard itself, so these are its own subject and the rubric exempts them. Not a finding.

**Findings**

- **F1 — LOW, consistency, `cmd/lym/testonlycode_linux_test.go:90-102`.** The test changes process-global runtime state (the GC target) and keeps `t.Parallel`. `PATTERN-test-speed` (`pattern/PATTERN-test-speed.md:257-258`) says a test "calls `t.Parallel` unless it touches process-global state: env, cwd or a shared fixture".
  - I don't count this as a BLOCKING violation. The list after the colon defines what counts as process-global state, and the GC target is none of those three.
  - The test does name the state in a comment, as the rule's second line asks. That comment says the setting "changes only how often the collector runs". That is true for correctness, but it also changes the GC load on every parallel test running alongside for the whole SSA load. The comment leaves that effect out.
- **F2 — MEDIUM, consistency, commit `fd5d633` (review range `47e0dc311..HEAD`).** The answer key is a decision record alone, and it asks to fix a defect: the `cmd/lym` tier1 binary is killed for memory at 4168-4209 MB (`_lym/discussion/decision-record.md:6-16`). No commit in the range carries the `Root-Cause:` trailer, which the rubric's "Root cause of a bug fix" bullet makes a finding.
  - Evidence: `git log 47e0dc31164575cb9ee904585b8c28e2205cfba0..HEAD`. The message body names causes (the SSA heap peaks and is kept, the cross-compile link peaks), but in prose, not as the trailer.

Tool calls:
1. A grep of the repository's docs, Go files and YAML for `TestCrossCompileLinux`, `heavyMemoryTurn`, `runtime/debug`, `SetGCPercent`, `-ldflags=-w` and `go build ./...`. The manifest held no search for docs or rule files outside `cmd/lym` that cite the changed test or behaviour.
2. `docs/benchmarks/test-redundancy.md:38-50`, plus greps of `pattern/PATTERN-test-only-code.md` and `PATTERN.md`. These checked that the doc entry naming `TestCrossCompileLinux`, and the guard's own pattern background, say nothing the diff makes stale. Neither was in the manifest.

I created no throwaway repositories.
