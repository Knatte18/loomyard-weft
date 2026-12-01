```yaml
lens: code-tests
outcome: reported
```

Task: review this diff's tests through the code-tests lens. For each behaviour the diff adds or changes, I named the test row that would fail if it broke.

**Per behaviour, the test that pins it**

- Bootstrap request answered with the kept binary of a named digest: `TestRun/AKeptDigestIsAnsweredWithItsBinary` (internal/farmlisten/run_test.go:177).
- Unknown digest gets no answer: `TestRun/AnotherDigestGetsNoAnswer` (run_test.go:178).
- Path-like or non-hex digest refused: `TestRun/ADigestThatIsNoHexGetsNoAnswer` (run_test.go:179).
- Request line not ending in a newline is refused (bootstrap.go:104 `line[len(line)-1] != '\n'`): none.
- Request not whole within the silence bound: none.
- Non-bootstrap opening replayed into the handshake (bootstrap.go route): `TestServerDialsTheNextCandidateAndFollowsAMovedListener` and every farm-connect test, through `farmkit.ConnectFarm`. The reflecting client test (farm_integration_linux_test.go) keeps the proof check.
- Start script, fresh fetch, check, probe and start: `TestStartScript/AStartWithNoServerFetchesAndStartsItAndALaterStartReusesIt` (pair_integration_linux_test.go).
- Pairing never in argv: same subtest, cmdline check.
- Later start reuses the installed server: same subtest.
- Installed server failing its probe on the binary is fetched again: `.../AnInstalledServerThatFailsItsProbeOnTheBinaryIsFetchedAgain`. A truncated ELF exercises the `*)` branch.
- Machine probe failure stops the script with exit 4 and no fetch: `.../AnInstalledServerThatFailsItsProbeOnTheMachineStopsTheScriptWithNoFetch`.
- Answer of another digest is deleted and never executed: `.../ABootstrapAnswerOfAnotherDigestIsDeletedAndNeverExecuted`.
- Script mode 0700, no CR: first subtest.
- Missing install directory created 0700: `.../TheInstallProgramCreatesAMissingInstallDirectoryForRootAlone`.
- Kept previous binary (`$previous`) tried after the installed one: none.
- Next candidate tried after a failed answer: none. The rig has one candidate (pair_integration_linux_test.go `Candidates: []string{opts.Addr}`).
- Probe that exits 0 but prints another handshake version leads to a fetch (pair.go startScriptRun `[ "$printed" = "$version" ]`): none.
- Handoff joins a new hub's pairing, the start exits 0, the live run and its directory survive: `TestHandoff/ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun`.
- Handoff of the same hub replaces that hub's pairing for the next dial (dial.go:98 `replace`): partial. `TestServerDialsTheNextCandidateAndFollowsAMovedListener` hands over the identical pairing and checks only the exit code and stderr. A `replace` that kept the old token or candidates would pass.
- Handoff of another version drains the server; the handing start waits and then serves: `TestHandoff/AHandoffOfAnotherHandshakeVersionDrainsTheRunningServerAndStartsOnceItExits`.
- Scheduler drain refuses queued and later requests and goes idle once granted runs end: `TestScheduler/ADrainRefusesTheQueueAndLaterRequestsAndIdlesOnceTheGrantedRunsEnd`.
- Draining or closed server refuses a same-version handoff (serve.go:256): none.
- Handoff socket readable by its owner alone, 0600 (handoff.go:360): none.
- Socket never answering leads to ErrRunning naming the holder: `TestRun/AHeldLockWhoseHandoffSocketNeverAnswersNamesTheHolder` and `AHeldLockWithNoPidFileNamesTheLock` (serve_test.go).
- A handing start stores nothing beside the running server: same TestRun rows, pairings-directory stat.
- Lock taken before the start probes; a handing start runs no probe (serve.go:142–152): none.
- `DecodeHandoff`: `TestDecodePairing/Handoff*` rows (pairing_test.go).
- Start-script frozen constants: `TestDecodePairing/StartScriptContract`.
- HandoffAnswer JSON field names frozen: the field-names row in `TestDecodePairing`.

**Findings**

1. MEDIUM, design, internal/farmserve/handoff.go:360. The handoff socket's owner-only mode is not pinned by any test. Removing the `os.Chmod(path, 0o600)` passes every test. Evidence: handoff.go:360. No test references `FarmHandoffSocketName` or the socket's mode (grep over `*_test.go`).
2. MEDIUM, design, internal/gatecli/pair.go (startScriptRun, `for binary in "$server" "$previous"`). Trying the kept previous binary when the installed one fails its probe has no test. D2 asks for this step. Evidence: pair.go startScriptRun loop. No test writes `lymdirs.FarmPreviousServerName` (grep found only dirs.go and pair.go).
3. MEDIUM, design, internal/gatecli/pair.go (startScriptRun candidate loop). "An answer that fails either check is deleted … and the start script tries the next candidate" is untested. Every `TestStartScript` rig has a single candidate, so a loop that stopped after the first failed answer passes. Evidence: pair_integration_linux_test.go `newStartScriptRig` `Candidates: []string{opts.Addr}`.
4. MEDIUM, design, internal/farmserve/serve.go:256. A draining or closed server refusing a same-version handoff has no test. Evidence: serve.go:256–258. No test matches "is ending".
5. LOW, design, internal/gatecli/pair.go (startScriptRun `probe`, `0) [ "$printed" = "$version" ]`). An installed server whose probe passes but prints another handshake version should be fetched again. No test covers it; the binary-failure row uses a crashing truncated binary.
6. LOW, design, internal/farmserve/dial.go:98. No test shows that `replace` makes the next dial use the handed pairing's token and candidates, or stores it. The only same-hub handoff, in `TestServerDialsTheNextCandidateAndFollowsAMovedListener`, hands over the identical pairing. Evidence: internal/farmlisten/server_linux_test.go, second `StartFarm` with the same `pairing`.
7. LOW, design, internal/farmlisten/bootstrap.go:104. A request whose 65th byte is not a newline, or one not whole within the silence bound, is answered by no test row. Evidence: run_test.go:177–179 has three rows, all ending in "\n".
8. LOW, design, internal/farmserve/serve.go:142–152. No test pins that the start probes run only after the lock is held, or that a handing start runs none. Moving `opts.Probe` before `TryAcquireWriteLock` passes every test. Evidence: serve.go:131–152. No farmserve test sets `Options.Probe` (grep).

Tool calls:
- grep over `*_test.go` for the handoff socket, the drain refusal, the previous binary and the `-test-handshake-version` flag: my context did not show whether any test references them.
- Read of internal/farmlisten/server_linux_test.go lines 40–110 and a grep for `Probe` in the farmserve tests: my context had only that test's diff hunk, not which pairing the second start hands over.
