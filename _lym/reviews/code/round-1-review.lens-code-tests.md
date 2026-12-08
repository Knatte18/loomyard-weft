```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or keeps, find the test that would fail if it broke, and report narrow or missing tests.

**Per critical behaviour, the test that pins it**

1. **`lym area start` refuses before any supervisor spawns**, so no hub runs unfenced. Pinned by `TestAreaCLI/StartRefusesWhileTheConfinementLivesInTenter` (`internal/areacli/cli_test.go:290-299`). It asserts the refusal and its way forward, and that no supervisor record was written.
2. **reed boot and the dobby/creel spawn refuse for a hub with `area.enabled` on and no area file.** Pinned by `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` (`internal/hubgeom/areaboot_linux_test.go:35-44`).
3. **The write check on access names** (`PathGrant.Writes`, and the device exemption in `CheckWrites`). Pinned by `TestCheckWrites`:
   - the row `ConfigWriteGrantOnGitconfig` uses `[]string{"read","write"}`;
   - the row `ConfigWriteGrantOnADeviceUnderDev` uses the `/dev/tty` device grant in `geometryOfHub` (`internal/areaengine/startchecks_test.go:50-58`).
4. **`AreaWriteDirs` picks write grants by the name `write`.** Pinned by `TestGrants/TheAreaWriteDirsAreTheWriteGrantsInTheAreaDirectory` (`internal/areaengine/grants_test.go:53`). `TestGrants/AGrantTheCheckRefusesFailsTheLoad` (`grants_test.go:68`) holds the access-name check that refuses an unknown name.
5. **`LYM_AREA_NARROWED` moved to `hubgeom.SessionNarrowedEnv`; its readers still refuse hub-wide daemons.** Pinned by `TestNarrowedSession` (`internal/hubgeom/areaboot_test.go:31-43`) and `TestHubDeps_ANarrowedSessionLeavesOtherTargetsToTheTick` (`internal/tendercli/cli_test.go:657`).
6. **`lym area deploy` from a host shell, a kept part** (refusals, `--drop`, `--since`, the deploy record update, and the filtering of hub paths out of the environment). The environment filter is still held by `TestEnvironmentWithoutHubPaths` (`internal/areacli/deploygit_test.go:15`). The rest has **none** since `area_test.go` was deleted.
7. **The `areaPathOf` exec-grant pick through `Executes()`** (`internal/areacli/geometry.go:316`). No test, but no test held it at the base either, and no area can start now. Not critical, no finding.
8. **The launcher's first wire message is now the hub root.** No test, but no area can start, so a break cannot land a running fence-less process. Not critical, no finding.

No narrow tests were added that one broad test should hold. The new `eventually` helper in `hostexits_test.go` and the rename `TestCheckKernel` → `TestCheckLegacyTIOCSTI` are fine.

**Findings**

- **MEDIUM · scope · `internal/areacli/area_test.go` (deleted), subtest `DeployRunsTheOperatorsCommandFromItsOwnClone`**
  - **Summary:** the removal dropped the only test of the kept `lym area deploy` flow, and no `Loosened-Check:` trailer names it.
  - **What is lost:** the refusal of a commit off the deploy branch, `--drop`, `--since` with y/n confirmation, the deploy command run from its own clone, and the deploy record leaving the commit recorded meanwhile still pending.
  - **Why it is fixable:** the flow needs no Landlock domain. The deleted test ran `hostDeploy` from a host shell over a seeded `deploy.json` in the area state dir, so it can be moved into a kept test (for example `TestAreaCLI`, with `newDeploySource` and `hostDeploy`). The record asks to remove only tests that need a Landlock domain, and it keeps the deploy record.
  - **Evidence:**
    - diff piece `007-internal-areacli-part3.diff:425-492`: the deleted subtest;
    - `.lym/burler/review-703475247/diff/006-internal-areacli-part2.diff:705-724`: `hostDeploy`;
    - `_lym/discussion/decision-record.md:13-18`;
    - `git log` of the range: no `Loosened-Check:` trailer.

**Tool calls**

1. A grep for the tests that reach the outside-area refusals, `path_from_exec`/launcher/`Supervise`, the test file list, and the `TestAreaCLI` header with its `refuses` helper. My context held the production code, not the surviving tests.
2. `geometry.go:300-335`, the `grants_test.go` subtests, `PathGrant` test literals, and the base `grants_test.go`. I needed to know whether `Executes()` and the access-name checks were tested before and after the change.
3. The test names in the `areaengine`/`areacli` supervisor, host-exit and client tests, and the test files that reference deploy. I needed to know whether any surviving test holds the deleted deploy, relay and attach flows.

I created no throwaway repositories.
