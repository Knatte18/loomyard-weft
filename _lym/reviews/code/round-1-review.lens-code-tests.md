```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or fixes, find the test that pins it and flag any narrow or redundant tests.

**Per critical behaviour, the test that pins it**

1. **The Record-Seed smoke test decodes the resume envelope from stdout alone.** This is the fix itself, and it lives in test code. The subtest `TestRecordSeedStuck_ResumeRunsDiscussion/Tapestry` exercises it (`internal/loomcli/smoke_recordseedresume_test.go:122-129`). Nothing would pin a revert to combined output deterministically, because a revert fails only on hosts that log a warning. This is a test harness behaviour: a break here lands no wrong code, loses no data and corrupts no record, so it is not critical. No finding.
2. **`RunWithEnvSplit` keeps stderr out of stdout and returns it apart, with exit code 0 and a nil error.** `TestRun_PassesTheEnvironmentAndCapturesOutput` pins it (`internal/testkit/lymbin/lymbin_integration_test.go:211-215`). It uses exact equality on both streams against the literal `helperEchoLogLine`, and that literal is not derived from the code under test.
3. **The combined runners keep returning both streams, in the order written, after the move from `CombinedOutput` to `runInto`.** The same test pins it: `Run` and `RunWithEnv` must return exactly `helperEchoLogLine + value` (`lymbin_integration_test.go:198-207`). The ordering is deterministic:
   - The helper makes two unbuffered writes in sequence, stderr first and then stdout (`lymbin_integration_test.go:36-39`).
   - `runInto` hands the same `*bytes.Buffer` to `cmd.Stdout` and `cmd.Stderr` (`lymbin.go:206`), so `os/exec` gives the child one shared pipe.
   - These are exact-equality assertions, at least as tight as the base's `out != "from-the-test"`, so no check was loosened.
4. **`runInto` kills the group on timeout and answers -1 with `ErrTimeout`.** `TestRun_KillsTheGroupOnTimeout` pins it for the combined path (`internal/testkit/lymbin/lymbin_integration_linux_test.go:20-60`), and that path shares the timeout branch with the split runner. No test covers the split runner's timeout on its own. That is one single case, and the rubric does not count it as a finding.
5. **A start failure answers -1 with a wrapped error.** No test pins it. This was already uncovered at the review base, and it is one single branch, so no finding.

**Narrow-test check.** The diff adds no new top-level test. It extends the existing environment test and renames it, which is the broad-test shape the repository asks for. None of the assertions are tautological or assert static prose.

**Findings:** none.

**Tool calls:** none. My inherited context already held everything this lens needed.

**Throwaway repositories created:** none.
