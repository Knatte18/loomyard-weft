```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I name the test that pins it, or none.

**Per critical behaviour:**

1. **A runner's owned copy of a root-owned file reads as owned by the run's uid, with the host bytes, and refuses writes.** This is the core of the fix.
   - Pinned by `TestRunnerNamespacesAndMounts` (`internal/farmserve/namespace_integration_linux_test.go`, the diff's copyCheck lines 121–139 and 151).
   - It checks `stat -c %u` against `$(id -u)`, so the expected value does not come from the code under test.
   - The sha256 comes from the host file, and `touch` checks that writes are refused. Without the fix the uid would read as the overflow uid, so the test fails.
   - It is added inside an existing broad test, which is correct economy.
   - The check is skipped where none of `/etc/ssh/ssh_config.d`, `/etc/default` or `/etc/profile.d` holds a readable root-owned file. That is acceptable.
2. **A tmpfs that an owned copy names is remounted read-only.**
   - Pinned by the row `AnOwnedCopyIsRemounted` in the existing `TestReadOnlyRemounts` table (`namespace_linux_test.go:44`). It is a row, not a new test, and its expected value is a literal.
   - The integration check `copy=refused` also covers it end to end.
3. **The `-owned-copy` flag round-trips from the server through `modeArgs` to `ParseRunnerArgs`.**
   - Pinned indirectly by `TestRunnerNamespacesAndMounts`: `-test-owned-copy` reaches the runner only through that round trip, so a break makes the copyCheck fail.
4. **The default mount steps copy `/etc/ssh/ssh_config.d`.** This is the production fix the board entry asks for, so a run's `ssh -G` passes the owner check.
   - Pinned by: **none**.
   - The test server replaces the default steps with `testSteps` (`cmd/lymfarm/main.go:272`), so `TestRunnerNamespacesAndMounts` never runs `DefaultMountSteps().OwnedCopies`.
   - `TestFarmRunRoute` (`internal/farmwire/route_enforcement_test.go:49`) asserts only that `DefaultMountSteps().Masks` contains `/run`.
   - `TestFarmPair` does not reach the system config either: every ssh call goes through `isolatedSSH`, which runs ssh with `-F <empty config>` (`internal/gatecli/pair_integration_linux_test.go:451`, used at the test's lines 533 and 544 through `sshHome`). With `-F`, ssh ignores `/etc/ssh/ssh_config` and therefore its `ssh_config.d` includes.
   - Deleting the entry from `DefaultMountSteps` would fail no test I found.

**Findings:**

- **MEDIUM**, class `design`.
  - **Location:** `internal/farmserve/launch.go:46` (`DefaultMountSteps`, `OwnedCopies: []string{"/etc/ssh/ssh_config.d"}`).
  - **Summary:** the production behaviour the fix adds, the default copy of ssh's included config directory, has no test that fails if the entry is dropped or misnamed. It fixes a failure seen on a farm run.
  - **Evidence:**
    - `cmd/lymfarm/main.go:272`: test servers replace the steps with `testSteps`.
    - `internal/farmwire/route_enforcement_test.go:49`: only `/run` in `Masks` is asserted.
    - `internal/gatecli/pair_integration_linux_test.go:451`: `isolatedSSH` passes `-F`, so `TestFarmPair` never reads the system config.
  - **Fix:** add an assertion beside the existing `/run` check in `TestFarmRunRoute`, or in another existing broad test, that `DefaultMountSteps().OwnedCopies` holds `/etc/ssh/ssh_config.d`. Do not add a new test.
- **Note for the handler, outside my lens:** `isolatedSSH` has passed `-F` since commit `1021f40a8` (2026-12-03), before the board entry's 2026-12-06 sighting. So it is unclear which `TestFarmPair` call met `Bad owner or permissions`. The rubric's own question, whether `TestFarmPair` passes in a farm run, cannot be settled from the tests, and the fix's link to that failure may deserve a check.

I found no narrow tests that one broad test could hold. The new coverage is one table row and one block inside an existing broad test.

I created no throwaway repositories.

**Tool calls:**
1. Grepped the calls of `TestFarmPair` (`pair_integration_linux_test.go:504–640`) to see which ssh path each takes. The context lacked the test's body past its first 30 lines.
2. Read the rest of `TestFarmPair` and `sshHome` (`pair_integration_linux_test.go:455–500`, 540–760) to find any ssh call that skips `isolatedSSH`. The context lacked them.
3. Ran `git log -S` on `isolatedSSH`'s `-F` line to date it against the board entry's sighting. The context lacked that history.
