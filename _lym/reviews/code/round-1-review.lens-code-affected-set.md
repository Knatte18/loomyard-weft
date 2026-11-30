```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads or describes it, and report any reader the diff leaves wrong.

**Per change, the set I found:**

1. **`reapTimeout` field replaces the `reapExitTimeout` constant at the engine's teardown sites** (`lock.go`, `lifecycle.go`, `hold.go`, `replace.go`, `strand.go`).
   - Readers of the constant:
     - `overlay.go:257,265`: `ReapSession`/`reapSessionVia` default to it when timeout is zero. They build no `Engine`. Covered in behaviour, but the constant's new doc mis-describes this reader (finding 2).
     - `strand_test.go:1174` (`TestSessionReapRoots` doc, "full reapExitTimeout"): still true for production engines. Not covered after the change (finding 3).
   - `&Engine{` literals that leave the field zero (`segmentcolor_test.go:30`, `panebin_test.go:292`, `overlay.go:278`): none of them reaches a teardown wait. Covered.
   - `docs/research/code-review-cost-per-input.md:90` and `docs/benchmarks/*`: research and measurement reports, exempt. Covered.
   - `pattern/PATTERN-test-speed.md` "Time is injectable" (a struct field, never a package var): satisfied. Covered.
2. **The force-kill step moves from `reedcli`'s `TestSmokeTeardown` to `reedengine`'s `TestDown_ForceKillsHangupImmunePaneChildren`.**
   - The removed step's name has no reference left in docs, code or `tools/sandbox/SANDBOX-REED-SUITE.md` (lines 254, 275 and 388 name only steps that remain). Covered.
   - The `smoke_teardown_test.go:1-3` header claims nothing about the force-kill. Covered.
   - `reedcli` helpers `processGone`, `paneProcessTree` and `posixProcessAlive` still have callers (`smoke_teardown_test.go:62,81,89,152,252`; `smoke_test.go:617,852`; `smoke_lifecycle_test.go:555`). `waitForCondition` still has callers in its watchdog files. No helper is left without callers. Covered.
   - `smokeReapLaunchCmd`'s doc names "TestSmokeTeardown's reap steps", which still exist. Covered.
   - The new file's `//go:build !windows` platform term, its `tiergate.Require(t, 2)` and its `KillOnCleanup` registration through `newColdScratchEngine` before the first boot satisfy PATTERN-test-speed and PATTERN-test-isolation. Covered.
3. **`TestSmokeTeardown`'s steps each get their own hub and run in parallel.**
   - PATTERN-test-speed "Tests run in parallel" bars `t.Parallel` for a test that touches process-global cwd. `deferHubRelease` (`smoke_test.go:492,537`) calls `os.Chdir` in its cleanup, and five parallel subtests now call it. Not covered (finding 1).
4. **`TestSmokeStatusStrandAcrossDriverSeeds` scenarios run in parallel.**
   - Its helpers (`newWiredPairFixture`, `registerBootstrapTeardown`, `runLoomCLIWithEnvNoFatal`) use no `Setenv` or `Chdir`; `smoke_helpers_test.go:59` documents the per-invocation env. Covered.
   - Its doc comment was updated. Covered.
   - `docs/benchmarks/test-suite-timing.md:325`, `docs/research/gate/septim-gate-bench.md:121-122` and `docs/research/gate-cpu-study.md:307` are measurement reports, exempt. Covered.
5. **Commit messages and departures.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. No departure needs one, so there is no finding under that bullet here; the dropped pre-down check falls under "Loosened checks", which another lens owns.

**Findings:**

1. **LOW, consistency.** `internal/reedcli/smoke_teardown_test.go:43-54` (`newHub` → `deferHubRelease`).
   Five subtests now call `t.Parallel` while each registers `deferHubRelease`, whose cleanup does `os.Chdir(os.TempDir())` and later restores a `prev` read from `os.Getwd`. That is process-global cwd, which PATTERN-test-speed's "Tests run in parallel" rule keeps out of parallel tests, and no comment names the state. Interleaved cleanups can leave the process cwd at `os.TempDir()`.
   Evidence: `internal/reedcli/smoke_test.go:488-539`, `pattern/PATTERN-test-speed.md:232-233`.
2. **LOW, consistency.** `internal/reedengine/lifecycle.go:1111`.
   The new doc says `reapExitTimeout` "is an engine's reap timeout". `ReapSession`/`reapSessionVia` also use it as their zero-timeout default, and they build no engine, so the doc mis-describes that reader.
   Evidence: `internal/reedengine/overlay.go:257,265`.
3. **NIT, consistency.** `internal/reedengine/strand_test.go:1174`.
   `TestSessionReapRoots`'s doc says Down "would block on it for the full reapExitTimeout". Down now waits on the engine's reap timeout, which equals the constant only for engines built by `New`/`NewOver`.
   Evidence: `internal/reedengine/lifecycle.go:1005`, `internal/reedengine/lock.go:132`.
4. **NIT, consistency.** `internal/reedengine/lock.go:57`.
   The field doc "a test of the force-kill sets a short one" names one current consumer, which prose's no-enumerated-consumer rule bars. "a test sets a short one" says the same without going stale.
   Evidence: `internal/reedengine/lock.go:56-58`.

Outside my lens, for the handler: the summary says "The assertions are the same", but the new test drops the pre-down check that no late child exists. It also takes its pid list from `paneProcessTreePIDsLocked`, the code under test, instead of an independent probe.

Tool calls:
- grep across `.md`/`.go`/`.yaml`/`.json` for the changed test names and `reapExitTimeout`: the manifest held no repo-wide search for docs that name them.
- grep for SIGHUP/immune/force-kill mentions in docs and the range's trailers: to find docs that describe where the force-kill is covered, which the manifest lacked.
- grep of the `watchdogreap`/`tmuxkit`/doc files for immune or SIGHUP wording, plus references to the removed step: to confirm none points at it.
- read of the `smoke_teardown_test.go` header and `SANDBOX-REED-SUITE.md` lines 250-280: to check whether they describe the old shape, which the manifest had only as grep lines.
