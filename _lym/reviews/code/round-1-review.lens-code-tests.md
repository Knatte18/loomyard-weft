```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or fixes, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

- **Fetch-first installs the hub's build over an installed server of another build, and keeps the older one as `lymfarm.previous`.** Pinned by the second half of `TestStartScript/AnInstalledServerOfAnotherBuildTakesTheHubsBuildUnlessTheFarmRefusedIt` (`internal/gatecli/pair_integration_linux_test.go:316-327`).
- **A build the farm's update record refused is never fetched first, and an installed server that fails on the machine still stops the script.** Pinned by the first half of the same subtest (`pair_integration_linux_test.go:303-314`).
- **A failed fetch-first falls through to the installed server or the previous one.** Pinned by `TestStartScript/AnInstalledServerThatFailsItsProbeStartsTheKeptPreviousOne` (`pair_integration_linux_test.go:253-267`). There the installed `cut` binary is another build and no candidate answers, so the fetch-first fails and the previous server must start.
- **A fetched answer of another digest is deleted, never executed, and leaves no `.fetch-*` file.** Pinned by `TestStartScript/ABootstrapAnswerOfAnotherDigestIsDeletedAndNeverExecuted` (`pair_integration_linux_test.go:330-352`). Its widened directory assertion still requires only the lock file and the script, so a leftover fetch would fail it.
- **The fetch-first and `install_fetched` run only while no farm server holds `lymfarm.lock`.** This guard is critical: a running server starts its runners from the installed path (`pair.go`, comment on `unlocked`), so replacing that binary under it runs the wrong build. **No test pins it.** Every `TestStartScript` subtest starts from an install directory where no server runs (reset at `pair_integration_linux_test.go:174-191`, `stop` before each next start). No other test in `internal/gatecli` drives the start script.
- **The prune keeps the hub's build, the builds the connected farms run, and in-progress `.keep-*` copies, and removes the rest.** Pinned by `TestPruneFarmServersKeepsOnlyTheBuildsInUse` (`internal/gatecli/farm_test.go:717-744`) at its own surface. Its expected values are literals, so it is not tautological. The `inUse` assembly in `startFarmOverSSH` has no test, but a break there loses no data and lands no wrong code: the bootstrap source is rebuilt by `keepFarmServer` on the next start. So that is no finding.

**Narrow-test check**

- The new start-script case is a subtest of the broad `TestStartScript`, sharing its rig.
- `TestPruneFarmServersKeepsOnlyTheBuildsInUse` is the only test of pruning, and no existing table could hold it.
- No narrow-test finding.

**Findings**

1. MEDIUM, design. `internal/gatecli/pair_integration_linux_test.go:298` (`TestStartScript`).
   - Summary: no test fails if the start script fetches and installs the hub's build while a running farm server holds `lymfarm.lock`. That would replace the binary the running server starts its runners from.
   - Evidence: the `unlocked` guard in `startScriptRun` (`internal/gatecli/pair.go`, diff hunk at the `unlocked()` and `install_fetched()` definitions). The `reset` and `stop` helpers (`pair_integration_linux_test.go:174-199`) mean every subtest starts with no server running.
   - Fix: add one step to the new subtest. Start the hub's build so it connects and holds the lock, put another build at the installed path, and run the script again. Then assert that the installed file is still that other build and that the running server took the pairing.

**Tool calls**
1. A grep of the `internal/gatecli` test files for subtest names and for references to the lock, keep and prune helpers, to find any test that runs the start script while a server holds the lock. My context lacked the full subtest list.
2. A grep of `internal` for other tests that drive the start script (`renderStartScript`, `startScriptRun`, `runInstallProgram`), to confirm none covers the lock guard elsewhere. My context lacked those references.
3. A read of `pair_integration_linux_test.go:375-484`, the rest of `TestStartScript` past the manifest's span, to check for a case with a running server.

I created no throwaway repositories.
