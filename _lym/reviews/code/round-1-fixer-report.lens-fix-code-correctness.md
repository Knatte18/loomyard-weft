```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness of the changed code in `verifygate.go`, `finalize_batch.go` and `verifygate_test.go`.

**LOW: `TestFailedTestsProbe_RunsOnlyNamedGoTests`, the `GoTestFailure` row**
- Summary: the expected call is a literal that holds only on the shell-quoting that `runtime.GOOS` selects.
- Evidence:
  - `FailedTestsCall(runtime.GOOS, …)` quotes through `verifyrun.QuoteArg(goos, …)`, so the quoted package `'example.com/m/a'` and the `'^(TestA)$'` pattern may differ on windows.
  - The first literal I wrote failed on this quoting, as the earlier gate run showed.
  - If the tier0 suite runs on windows, this row fails there.
  - This is the reviewer's own "unverified" point, and I found nothing in my context that settles it.

No other findings. I walked these cases through the code:

- **`failedTestsRun`:** the named results `call` and `tests` are reused by `:=` next to the new `named` and `err`, so nothing is shadowed. The caller in `rerunTestFailure` discards the middle value correctly.
- **`failedTestsProbe`:**
  - A log with a leaked-process package (`Test == ""`) gives `testsProbe{}`, so no probe runs and nothing is recorded as a whole-package pass.
  - An unreadable or absent log also gives the zero probe.
- **`repeatsFailure`:**
  - A log naming `TestA` with exit 1 counts as a repeat.
  - A log naming `TestOther`, a build failure, or an unreadable or empty `Log` (the `ReadFile` error is logged) all give false, so the whole gate runs.
  - A probed test failing beside a non-named failure makes `RerunTargets` return `ok == false`. That gives false, which is conservative: the whole gate runs.
  - The tier comes from the `--tier` flag and the report's `tier0` line, so `FailedTest` equality matches.
  - The status checks are unchanged (`ExitCode <= 0` returns early, the same as the old `> 0`).
- **Callers:** the initial chain gate passes `testsProbe{}`, and `gateChainCommit` branches on `probe.call != ""`. When a probe repeats, `failed = result` is the probe's result, and its log names the probed tests for the fixer.
- **Tests that fail with the defect in place:**
  - The red-check runs the fixer reported failed as expected.
  - Forcing `repeated` to true failed `FailedOnANonProbedTest` and `FailedToBuild`.
  - Removing the `Test == ""` guard failed `LeakedProcessPackage`.

Tool calls made: none. My context already held every changed file, the review and the red-check output.

Throwaway repositories created: none.
