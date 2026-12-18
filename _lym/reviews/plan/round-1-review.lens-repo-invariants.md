```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked three things: test seams and tier tags, doc text the card makes false, and whether the card passes its own gate after the earlier cards land. Two invariants break: card 9 leaves `peercli`'s test failing until card 10, and two docs go stale with no card editing them.

**Per card:**

| Card | Test seams and tier tags | Doc text | Card order |
|---|---|---|---|
| 1 | held | held: edits `peerengine/doc.go` and `PATTERN-lym-files.md` | held: only `peerengine_test.go:255,259` read `Record.Setup` and `PeerSetupAppliedName`, and card 1 edits that test |
| 2 | held | held | held |
| 3 | held: test in the tier1 entry file | held | held |
| 4 | at risk: no file named for the new tier1 `sh -n` test | at risk: background list of peers-directory files (finding 4) | held: the one `SetupSSHD` caller, `sshd_integration_linux_test.go:78`, is a test card 4 edits; `peercli` `TestPeerVerbs` still passes |
| 5 | held | held | held |
| 6 | held | held: edits `unboundedWaitFiles` and the daemon-wakeups background | held |
| 7 | held | at risk: finding 4 | held |
| 8 | at risk: no file named for the tier0 and tier3 tests | at risk: finding 4 | held |
| 9 | held | held | **broken** (finding 1) |
| 10 | held: no reflective seam test over `deps` in `peercli` or `machinecli` | held | held |
| 11 | held | held | held |
| 12 | held | held | held |
| 13 | held | **broken** (findings 2 and 5) | held: `TestFarmPair` and `TestWriteFarmMachineSetup`, the tests that read `lymdirs.FarmSetupScriptName`, are both edited |
| 14 | held | held: edits `farmserve/doc.go`, whose package sentence at line 391 it says follows | held |
| 15 | held | held | held |

**Findings:**

1. **MEDIUM, design. Card 9 (`09-start-engine.md`): card order.**
   Card 9 makes `Record.SetupPort` return the new `SSHPort` field. It changes `storeSetupDestination` only to check the port with `sshdest`, so `offer --ssh` still stores only `Record.SSH`.
   `peercli`'s `setupNote` (`internal/peercli/verbs.go:64`) then always takes the "offers name no SSH destination yet" branch. The `TestPeerVerbs` revoke row wants the script path in that note (`internal/peercli/cli_test.go:183,199`), so it fails from card 9 until card 10 rewrites the notes.
   Card 9 lists no `peercli` target. Any gate whose scope reaches packages that depend on `peerengine` fails between the two cards.
   Fix: card 9 also has `storeSetupDestination` record `SSHPort` from the destination's port, which keeps `setupNote` and `runOffer`'s port-moved note true. Otherwise card 9 and card 10 must land in one batch, which the plan does not state.

2. **MEDIUM, consistency. Card 13 (`13-hub-drops-windows-script.md`): doc made false.**
   `internal/gateslot/doc.go:153` says "The farm machine's setup script, which `lym gate farm pair` writes, installs them". After card 13, pair writes no script, and per the overview's Shared Decision "packages" no root step installs a hub's packages.
   Card 13 edits `internal/gateslot/template.yaml` but not `internal/gateslot/doc.go`, and no other card lists it.
   Fix: add `internal/gateslot/doc.go` to card 13's Edit list.

3. **MEDIUM, design. Cards 4 and 8: one tier per test file.**
   `PATTERN-test-speed` (`pattern/PATTERN-test-speed.md:28`) says the functions of one test file name one tier. Lines 123 and 136 bar `exec.Command` and `lymbin.` from a file of tier0 tests.
   - Card 4 deletes `TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts`, the only test in `setup_integration_test.go`. It adds tier0 `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` and tier1 `TestThePeerSetupScriptPassesTheShellSyntaxCheck`, which runs `sh -n`, without naming either test's file.
   - Card 8 adds tier0 `TestUserUnitsReadEveryRecordedState` and tier3 `TestContract_TheRealSystemctlAnswersAsRecorded`, which runs the real `systemctl`, without naming the files either.

   Fix: each card names the file for each test. Card 4's `sh -n` test goes in `setup_integration_test.go`, so that file is kept rather than emptied. Card 8's contract test goes in a file of its own.

4. **LOW, consistency. Cards 4, 7 and 8: background list of peers-directory files.**
   `pattern/PATTERN-lym-files.md:134-137` lists what the peers directory holds. Card 4 adds `lym-farm-setup.cmd` there through `WindowsSetupScriptPath`, card 7 adds `peer-service.lock` and card 8 adds `peer-service.log`.
   Only card 1 edits that background, and only for the boot rule and the setup-record directory.
   Fix: the card that adds each file also edits the background's list, or card 1's edit names all three.

5. **LOW, consistency. Card 13: `internal/lymdirs/doc.go`.**
   `internal/lymdirs/doc.go:29` says `FarmMachinesDirName` holds "each farm machine's setup script and record". Card 13 deletes `FarmSetupScriptName` and stops the script write, but lists `internal/lymdirs/doc.go` under Uses rather than Edit.
   Fix: move it to card 13's Edit list.

I created no throwaway repository.

Tool calls (4):
1. Grepped for reflective seam tests in `peercli` and `machinecli`, the `SetupSSHD` callers and readers of `FarmSetupScriptName`, `OwnFarmStartLogName` and `spawnOwnUserServer`: the manifest did not cover callers outside the files it read.
2. Mapped `pair_integration_linux_test.go:238` and `farm_test.go:936` to their test functions, and listed the docs that name the old setup scripts: needed to see whether the edited tests cover those uses and which docs no card lists.
3. Read the matching doc lines in `PATTERN-lym-release`, `gateslot/doc.go`, `lymdirs/doc.go`, `PATTERN-lym-files`, `PATTERN-gate-farm`, `farmserve/doc.go` and `gatecli/doc.go`: needed the exact text to judge whether it goes stale.
4. Grepped `peercli/cli_test.go` for the old note assertions, other tests reading `SetupScriptPath`, and the one-tier-per-file lines of `PATTERN-test-speed`: needed for findings 1 and 3.
