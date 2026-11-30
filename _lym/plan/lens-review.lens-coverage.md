```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked that every decision, criterion and branch the cards introduce has a test row that would fail if it broke.

**Findings**

1. **MEDIUM — D6 acceptance criterion, card 16.** The tier0 criterion says a test pins that `lym gate farm pair` *writes* a wildcard listen address. `TestPickListenAddress` checks only the address that `pickListenAddress` returns. The write through `configengine.Set` to the machine layer is reached only by the tier1 `TestFarmPair`. Evidence: card 16, `TestPickListenAddress` and `TestFarmPair`; the record's acceptance criteria, D6 bullet. A tier0 row over temp `configengine.Dirs` is feasible: `internal/gateslot#TestConfigSpec_SetNestedKeys` uses that pattern.

2. **MEDIUM — card 5, the branches that move out of the deleted tests.**
   - `TestRunTierProcessCap` and `TestRunTierMemoryGuard` are deleted.
   - Without them, no row reaches these branches of `runTierCommands`:
     - exit 0 turned into 1 by a tripped process cap;
     - a guard kill's mapping into `memoryStopped` and `slicePressure`;
     - the `unfinishedTestsLine` cause, which the deleted test asserted names `TestHog` (`internal/gatecli/tierrun_test.go:529`).
   - The card says `TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap` covers them. That test covers the kernel memory cap only, not the process cap or the guard kill.
   - Evidence: card 5, Tests paragraph; `internal/gatecli/tierrun.go:180-203`.

3. **MEDIUM — D2, the start script and the piped bash program, card 16.**
   - No row runs `renderStartScript`'s script or the bash program the command pipes in. That program:
     - strips carriage returns;
     - creates the install directory with mode 0700;
     - writes `start-<hub>` with mode 0700;
     - execs `lymfarm serve` with the pairing on stdin, never in argv.
   - The Constraints say "a test runs it without the `wsl` prefix … against a directory the test names". The tier1 tests start `lymfarm serve -install-dir` directly instead.
   - Evidence: card 16, Tests; decision record, Constraints, the start-script line.

4. **MEDIUM — Constraint on non-root servers in a user and mount namespace, cards 13, 15 and 16.**
   - The Constraint says a test starts every non-root server inside an unprivileged user and mount namespace.
   - The Shared Decision "scope of this part" defers this ("needs no non-root test option yet"), and the tier1 rows start `lymfarm serve` bare.
   - The deferral has no `Added after Discussion` entry behind it.
   - Evidence: `00-overview.md`, Shared Decisions; decision record, Constraints.

5. **MEDIUM — D7 frozen shape, card 8.**
   - `TestDecodePairing` pins the JSON field names of `Pairing`, `Hello` and `Handoff`.
   - No row pins the field names of `UpdateRequest` and `UpdateChunk`, which the Takes line freezes as "the shape of the update frames".
   - No row pins card 9's frame header layout either: type, run id, sequence and length, as exact bytes. A later build could reorder the header with every test green.
   - Evidence: card 8, Tests; card 9, Tests; decision record, Takes line.

6. **MEDIUM — D3, one held connection per caller, card 13.**
   - "A second connection from a farm machine already held replaces the first" has no row.
   - Neither has "drops the farm from the state" when a connection ends.
   - Evidence: card 13, Intent and its `TestRun` rows.

7. **MEDIUM — D3, the 64 KiB cap on the read side, card 9.** `Receive` refusing a header that announces more than `MaxFrameBytes` has no row. `TestConn` covers only `Send`'s refusal. Evidence: card 9, `TestConn` rows.

8. **MEDIUM — D2, one pairing per hub and several callers, card 11.**
   - `Run` loads every stored pairing and holds one connection per caller.
   - No row holds two hubs' pairings and checks that both callers are dialled and held.
   - Evidence: card 11, `TestRun` rows.

9. **MEDIUM — card 15, the refusals of `runFarmListen`.** Only the row for `gate.farm.enabled` false in the template hub is planned. These have no row:
   - outside a hub;
   - `gate.farm.listen` empty while enabled;
   - the token file missing.

   Evidence: card 15, Intent ("These refusals are reached by a hub with the template's config, the test's first row").

10. **MEDIUM — card 16, `startFarmListener`'s branches.** These have no row:
    - a live listener on the same address is not started again (the second pair row asserts the token and the address only);
    - a listener live on an old address is ended through `runproc.EndRole` before the new one starts.

    Evidence: card 16, Intent and `TestFarmPair`.

11. **MEDIUM — D2 candidate seam, cards 15 and 16.**
    - The record says the candidate list comes through one seam, "which a test on one machine fills with a loopback address".
    - `farmCandidates` drops loopback, and `pairSeams` carries no candidate seam.
    - So in the tier1 listener tests the `Candidates` frame replaces the loopback pairing with the host name and LAN addresses. On a host without those, the restart rows of `TestFarmListenAuthenticatesTheFarm` reach nothing.
    - Evidence: card 15, `farmCandidates`; card 11 ("A `FrameCandidates` … replaces the stored pairing's candidates"); decision record, D2.

12. **LOW — card 11.** The rule that a handshake resets the backoff to 1 s has no row, and neither has the rule that a failed proof counts as a failed pass. Evidence: card 11, `TestRun` rows.

13. **LOW — card 12.** The `lymfarm` exits have no row: 3 on `ErrRunning`, 2 on an unknown mode, 1 on any other error. The card plans no test of its own, and no tier1 row starts a second server. Evidence: card 12, Intent.

14. **LOW — card 3.** The refusal rows of `decodeConfig` cover a missing port and port 70000. A non-numeric port and port 0 have no row. Evidence: card 3, Tests.

15. **LOW — card 9.** `Mux` dropping a frame of an unregistered run id has no row. Evidence: card 9, `TestMux`.

16. **LOW — card 9.** `Handshake` states no bound for a peer that connects and never sends its challenge, and no row covers it. A silent dialler could hold the listener's handshake forever. Evidence: card 9, Intent; `Timing.Silence` is described only after the handshake.

17. **LOW — card 14.** `run` installing `lymfarm` before `lym`, and a failed `lymfarm` build stopping the deploy before `lym`, are pinned only through the order of `programs()`. Evidence: card 14, Tests.

18. **LOW — card 7.** The empty-scope path of `runListed` through the executor has no row; the new test drives only `runGreenAware`. Evidence: card 7, Tests.

No further tool calls were made.
