```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for a test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. **A later run with the same key starts from the kept tree and skips the build.** The server drops `Commands[0]`, the result sets `BuildReused`, and the caller trims its commands and logs the reuse.
   - Pinned by the new `TestRunFarmAttempt` row "a later run of the call's build starts from the tree the first one kept" (`internal/gatecli/farmattempt_integration_linux_test.go` ~L256–284).
   - If the reuse or the keep broke, the second run would build again, its log would hold "the build ran", and the row would fail.
2. **A second keep of a key leaves the first build.** Pinned by `TestBuildStoreKeepsALaterRunsTree` (`internal/farmserve/buildstore_test.go` ~L33–55): the second build's file `other` must be absent.
3. **The copy keeps file modes, modification times and symlinks.** Pinned by `TestBuildStoreKeepsALaterRunsTree`.
4. **A key that is not a single path name is refused, so it cannot escape the hub's build store.**
   - `TestBuildKeyPattern` pins the regex.
   - No test pins the drop in `runSession.run`. That is a single branch, so it is no finding.
5. **A trim removes a kept build whole.** Pinned by `TestTrimRemovesEveryKindOfItem`, which adds `keptBuild` to the items that must be gone.
6. **Only a passing build is kept.** `Attempt.FirstPassed` runs only after the first command exits 0, with no guard stop and time left. The copy only becomes `build` once it is whole. **No test pins this.** It is finding F1.
7. **Not critical, so no finding:**
   - The fallback to building after a failed lay-out. A break fails the run; it does not land wrong code.
   - Leaving `sentBase` out after a reused run. A break gives a no-verdict and a rerun here.
   - `farmBuild` keying by `callID`. A break only loses the reuse. Whether the "show it with a call" demonstration is missing belongs to the scope lens.

**Findings:**

- **F1 — MEDIUM, design. Location: `internal/gaterun/attempt.go` ~L151.**
  - Nothing tests that a failed, stopped or timed-out first command keeps no build.
  - Evidence: the new condition `if i == 0 && attempt.FirstPassed != nil && result.ExitCode == 0 && bounded.Err() == nil && !result.Stops.Stopped()`. No test in `internal/gaterun/*_test.go` mentions `FirstPassed`; the grep for `FirstPassed|BuildKey|BuildReused|keepBuiltTree` found only `buildstore_test.go` and `farmattempt_test.go` in the farm packages.
  - Why it is critical: if this broke, the farm would keep a failed or partial build's tree. Later runs of the call would skip the build and test stale or partial output, which can give a wrong green verdict.
  - Fix: add a row to the existing `TestRunFarmAttempt`, where a first run whose build fails (for example `: > built/output; exit 1`) leaves nothing that a second run of the same key reuses. Alternatively, add an assertion to an existing gaterun attempt test that `FirstPassed` is not called when the first command fails.
- **F2 — NIT, consistency. Location: `internal/farmlisten/socket_test.go` L64.**
  - The assertion now checks for "protocol 9", but its failure message still says "want a refusal naming protocols 1 and 8".
  - Fix: change the message to "1 and 9".

**Narrow tests:** none. `TestBuildKeyPattern` is one table test of the key rule. `TestBuildStoreKeepsALaterRunsTree` covers store details that the integration row does not, so neither repeats an existing test.

I created no throwaway repositories.

Tool calls:
1. Grep of test files for the new symbols: to find which tests reach `FirstPassed`, `BuildKey`, `keepBuiltTree` and `buildKeyPattern`. My context did not list the test files.
2. Grep of gatecli tests for `farmBuild`/`callID` and `followUpLease`/`sentBase`: to check whether the call-id key and the `sentBase` handling have tests.
3. Grep of the farm route integration test for `SharedBuild`, and a list of the gaterun tests: to check for a call-level shared-build row and any `FirstPassed` test.
