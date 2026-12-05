```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the diff. For each behaviour the diff adds or fixes that broke before or is critical, name the test that pins it, and judge whether the diff's tests are lean.

**List, per critical behaviour:**
- **`StartRootFarm` skips its test when the calling thread runs under no_new_privs.** This broke before: the dotnet root-mode farm test failed on septim with `newuidmap: write to uid_map failed`.
  - Pinned by `TestStartRootFarm_SkipsUnderNoNewPrivs` (`internal/testkit/lymbin/farm_integration_linux_test.go`), but only on a host that has `newuidmap`, `newgidmap` and a subordinate range, such as Neve or septim.
  - On a host that lacks either one, the test would still pass with the fix removed. See the finding below.
- **The prctl read failing is a fatal path.** No test covers it, and none is needed: it is a single error branch and guards nothing critical.
- **Lean tests:** the diff adds one test and no narrow duplicates. No existing test covers `StartRootFarm`'s skip paths, so nothing could be merged into a broader one. The gatecli tier2 test `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` is a .NET flow test marked for upkeep and is no home for this case. No finding.

**Findings:**

1. **LOW, design.** Location: `internal/testkit/lymbin/farm_integration_linux_test.go:37`.
   - **Summary:** the test asserts only `started.Skipped()`, not which skip happened. On a host without `newuidmap` or `newgidmap` on PATH, or without a subordinate range, `subordinateRanges` skips the subtest with the fix removed too. The test then passes without checking the no_new_privs path.
   - **Evidence:**
     - The skips in `subordinateRanges` run before any map write (`internal/testkit/lymbin/farm_linux.go`, the `exec.LookPath` loop and the `!ok` branch).
     - The board entry's `20261204T114948Z-tier2-1672587.log` shows a farm run where `newuidmap` was not on PATH.
     - The summary's own `## Tests` paragraph names that limit ("on a host with `newuidmap` and a subordinate range").
   - **Fix:** run `StartRootFarm` against a `testing.TB` wrapper that records the `Skipf` message, like `recordingTB` in `internal/testkit/tiergate`'s tests. Then assert the message names no_new_privs, for example that it equals the literal `lymbin: a root-mode farm needs the setuid newuidmap and newgidmap, which run without privilege under no_new_privs`.

I made no tool calls and created no throwaway repositories.
