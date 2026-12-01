```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I name the test that would fail if it broke, or none.

**Per behaviour, the test that pins it**

1. **`ProbeMachine` refuses a listed swap; `serve` and `--probe` exit 4 naming the cause.** Pinned by `TestStartProbes/AListedSwapRefuses` (`internal/farmserve/probe_integration_linux_test.go:750-754,784-791`).
2. **A missing `wsl.conf` refuses.** Pinned by `TestStartProbes/AMissingWSLSettingsFileRefuses` (:755-759).
3. **A closed-port connect that hangs past its bound refuses.** Pinned by `TestStartProbes/AClosedPortConnectThatHangsRefuses` (:760-764).
4. **The default closed port is refused and passes (empty address, bind then close).** Pinned by `TestStartProbes/SeptimsSetupPasses` (:749). `ProbeFlags` sets no `-test-closed-port`, so the self-closed path runs there.
5. **A connect to the closed port that is accepted refuses** (`probe.go` `probeClosedPort`, the `err == nil` branch). None.
6. **The header-only swap list passes, Septim's `9p` drivers line passes and Septim's `wsl.conf` passes.** Pinned by `SeptimsSetupPasses`, and at the reader level by `TestProbeReaders/AHeaderAloneListsNoSwap`, `SeptimsDriversMountIs9pWithNoDrive` and `SeptimsWSLSettingsTurnInteropOff` (`probe_test.go`).
7. **The drive-letter refusal (`probeWindowsDrives`, `isWindowsDrive`).** None. The record leaves it untested on purpose ("D9's drive-mount refusal is left untested"), so this is no finding.
8. **The `wsl.conf` with interop on (present, `enabled=true`) refuses.** None. The criterion asks only for a missing file, so this is no finding.
9. **`ReadWSLConf` strips `#` comments and quotes, and lower-cases sections and keys.** Partly pinned. Lower-casing is covered: `interop.appendwindowspath` in `SeptimsWSLSettingsTurnInteropOff`. Comment and quote stripping have no row, and no recording holds either.
10. **The namespace probe passes:** the runner's `-probe` mode, `RunInit`'s early return, and `ParseRunnerArgs` with no directory. Pinned by `SeptimsSetupPasses`. A broken early return would start the commands' process with an empty run directory and fail the probe.
11. **The namespace probe fails** (`probeNamespaces`' error, naming stderr). None. Nothing drives a failing mount step through `--probe` or `serve`, for example `-test-read-only` on a path that does not exist.
12. **A failed seccomp install names `wsl --update`** (`sandbox_filter_linux.go:62,67`). None. It cannot be provoked on a kernel that has seccomp, so the gap is low.
13. **`ParseRunnerArgs` refuses `-probe` with a directory, and no `-probe` with no directory.** None.
14. **`SelfCheck` passes and `--probe` prints the handshake version 1.** Pinned by `SeptimsSetupPasses` (:776-781).
15. **`SelfCheck` fails, giving exit 5 (`exitBinary`) and `ErrSelfCheck`.** None.
16. **Each reader is held to this host's tables.** Pinned by `TestProbeReadersMatchThisHostsTables` (Swaps, Mounts).
17. **Each reader runs over every recording at tier0.** Pinned by `TestProbeReaders`, including `NevesMountTableKeepsEveryLine`.
18. **`parseMountTable` now keeps the mount's source; the runner's remounts are unchanged.** Pinned by `TestReadOnlyRemounts` (field rename only) and `NevesMountTableKeepsEveryLine`.
19. **The start script hands its arguments to `serve`.** Pinned by `TestStartScriptInstallsAndStartsTheServer` (`pair_integration_linux_test.go:87-91`). Without `"$@"`, the server leaves the test mode and its namespace probe fails as non-root.
20. **`serve` exits 3 on a held lock once its probes pass.** Pinned by `TestServerDialsTheNextCandidateAndFollowsAMovedListener` (`server_linux_test.go:35-37`).
21. **`startInNamespaces` falls back when the nested user namespace is refused.** This refactor moves the fallback out of `runSession.startRunner`, and its coverage stays as before (the runner tests). Nothing new pins the probe's own use of the fallback.

**Findings**

- **MEDIUM, design.** `internal/farmserve/probe.go`, `probeNamespaces`: no test drives the namespace probe's failure.
  - D9 says "any probe failing stops the server with a line naming the cause".
  - The namespace, mount or seccomp probe is the one D9 probe with an error path no row reaches. A mount-step failure could be provoked through `-test-read-only` on a missing path, and both `--probe` and `serve` should then exit 4.
  - Evidence: `probe_integration_linux_test.go:742-765` has rows only for swap, `wsl.conf` and closed port; `probe.go` `probeNamespaces` holds the error return.
- **MEDIUM, design.** `cmd/lymfarm/main.go`, `probeCommand`: exit 5 (`exitBinary`) for a failed self-check has no test.
  - The board entry exports "one exit code for a machine probe failure and another for the binary's own failure", which the start script and the farm's self-update read.
  - Only exit 4 and exit 0 are pinned. Swapping 4 and 5 for the binary path, or a `SelfCheck` that never fails, passes every test.
  - Evidence: `001-cmd-lymfarm.diff:104-123`; `probe_integration_linux_test.go:776-786` asserts only codes 0 and 4.
- **LOW, design.** `internal/farmserve/probe.go`, `probeClosedPort`: the "accepted" branch (`err == nil`) has no row.
  - A listener at the injected address would drive it.
  - Evidence: `003-internal-farmserve-part1.diff:395-400`.
- **LOW, design.** `internal/farmserve/launch.go`, `ParseRunnerArgs`: the new refusal of a directory count that does not fit `-probe` has no row.
  - Evidence: `003-internal-farmserve-part1.diff:85-92`; a grep for `ParseRunnerArgs` in test files finds none.
- **LOW, design.** `internal/farmserve/probe.go`, `ReadWSLConf`: comment and quote stripping, stated in its doc comment, have no row.
  - The stand-in rule bars a hand-written `wsl.conf`, so this needs a recording that holds a comment or a quoted value.
  - Evidence: `003-internal-farmserve-part1.diff:570-596`.
- **LOW, design.** `internal/farmserve/sandbox_filter_linux.go`: the `wsl --update` way forward on a failed seccomp install has no row.
  - The decision asks for it. It cannot be provoked on a kernel that has seccomp, so this is noted rather than pressed.
  - Evidence: `004-internal-farmserve-part2.diff:51-68`.

**Tool calls**

1. grep of the test files for `ParseRunnerArgs`, `wsl --update`, `renderStartScript` and `-probe`, and a listing of `cmd/lymfarm` tests: the manifest did not show whether existing tests cover these new behaviours.
