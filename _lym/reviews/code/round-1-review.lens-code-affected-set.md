```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what each change forces outside the lines it touches.

**Per change, the set found:**

1. **`t.Parallel` added to 13 top-level tests** (12 tier2 tests and the tier0 guard `TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField`).
   - Doc comments and file headers of the changed tests: none says the test runs serially or sets process state. Covered.
   - `PATTERN-test-speed`, "Tests run in parallel": the newly parallel tests now satisfy it. Before `t.Parallel` they call only `tiergate.Require` and `tmuxBinaryPath`, which reads `LYM_LOOM_TMUX` and never writes it. Covered.
   - The `runLoomCLIWithEnvNoFatal` doc at `internal/loomcli/smoke_helpers_test.go:56-59` already describes parallel tests passing variables without `t.Setenv`. Covered.
   - Repository docs naming these tests (`docs/benchmarks/test-suite-timing.md`, `docs/benchmarks/test-redundancy.md`, `docs/research/...`) are measurement reports and exempt from staleness. Nothing in `PATTERN.md` or `pattern/` names these tests. Covered.
   - Declared PATTERN changes: this directive declares none, so there is nothing to land.
2. **`startOK` in `TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand`: its variadic changes from CLI args to extra environment, and `t.Setenv("TMUX")` is removed.**
   - Callers: both calls sit in the same function (`smoke_starttail_test.go:88` and `:105`), and both are updated. Covered.
   - Test doc at `smoke_starttail_test.go:41-48` ("with or without $TMUX naming reed's own server") still holds, because the variable now reaches the one `loom start` subprocess. Covered.
   - Environment path: `lymbin.RunWithEnv` → `runUntilDone` sets `cmd.Env = append(os.Environ(), extraEnv...)` (`internal/testkit/lymbin/lymbin.go:175-176`). The appended `TMUX` is the last occurrence, so it overrides an inherited one. Covered.
   - `Loosened-Check:` rule: no assertion is widened or removed. Covered.
3. **Commit message and change description of the range.**
   - Commit `547298fb5` says "Thirteen top-level tmux-tier tests … They now call t.Parallel, as does the repository-scan guard", which makes 14. The diff makes 13 tests parallel: 12 tier2 tests and the tier0 guard. Finding 1.
   - The summary's "What changes" file list matches the diff. Covered.
   - The summary's "What stays serial" names only the cobra test and the `t.Setenv` tests. Finding 2.
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are present, and none is needed.

**Findings:**

1. **Severity:** NIT
   - **Class:** consistency
   - **Location:** commit message of `547298fb5`
   - **Summary:** the message counts thirteen tmux-tier tests plus the repository-scan guard. The diff adds `t.Parallel` to 12 tier2 tests and one tier0 guard, 13 in all.
   - **Evidence:** `.lym/burler/review-2421744740/diff/001-internal-loomcli.diff`, the 13 added `t.Parallel()` lines; `bootstrap_test.go:586` holds `tiergate.Require(t, 0)`.
2. **Severity:** LOW
   - **Class:** consistency
   - **Location:** `_lym/landing/summary.md:46-49`
   - **Summary:** "What stays serial" names only the `cobra.EnableTraverseRunHooks` test and the `t.Setenv` tests. Tests that swap the process-global logger also stay serial, and so do many tier0 tests that name no process state. The section reads as if it covered every remaining serial test.
   - **Evidence:**
     - `internal/loomcli/landingdeps_test.go:288` ("It stays serial because logcapture swaps the process-global logger")
     - `internal/loomcli/looplock_test.go:104`
     - `internal/loomcli/looparm_test.go:28`
     - `internal/loomcli/bootstrap_test.go:38` (`TestMustSpawnDriver`, a pure table test with no `t.Parallel`)

Tool calls:
- One grep over `docs/benchmarks`, `docs`, `pattern`, `PATTERN.md` and `internal` markdown for the changed tests' names. The manifest had not searched repository docs for references to the newly parallel tests.
