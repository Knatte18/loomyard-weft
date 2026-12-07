```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke, and flag narrow tests that one broad test could hold.

**Per critical behaviour, the test that pins it**

1. **A hub grant adds to the defaults without restating them.** This is the per-name merge. Pinned by `TestGrants/AHubGrantAddsToTheDefaults` (`internal/areaengine/grants_test.go`) and, end to end, by `TestArea/APaneStartsFromTheAreasShellAndTakesTheGrantList` (the granted file is read, the ungranted sibling is denied).
2. **A grant the check refuses fails the load and names the grant.** Pinned by `TestGrants/AGrantTheCheckRefusesFailsTheLoad`.
3. **A config write grant on a host input is refused, and a device file is exempt.** Pinned by `TestCheckWrites` rows `ConfigWriteGrantOnGitconfig` and `ConfigWriteGrantOnADeviceUnderDev`.
4. **Private keys stay denied while `~/.ssh/*.pub` is granted.** Pinned by the existing `TestArea/APaneTakesAClaudeAccountAndReachesSSHWithoutAKey` (the `id_ed25519` read is denied; it runs while `id_rig.pub` exists) and by the new step reading `id_rig.pub`.
5. **No unlisted `LYM_` variable reaches the area.** This guards against secret leakage. Pinned by `TestArea/StartBootsAServerInsideTheDomain` via `LYM_UNLISTED` in `secretNames`, and by `TestEnv`.
6. **The first pane and every later pane start bash with `--rcfile`, not `~/.bashrc`.** This is the Root-Cause fix. Pinned by `TestServerSpawnArgv/AnAreaStartsTheFirstPaneFromItsRCFile` and `TestPinGeometryOptionsLocked/AnAreaSessionStartsItsShellWithNoHostStartupFile`. End to end, the new `TestArea` step checks `HISTFILE` and the prompt in a new window, so it exercises the pinned default-command; the first pane is pinned by the unit test only.
7. **`PATH` is cut to the execute rows.** Pinned by `TestGrants/AreaPathKeepsTheHostsExecutableDirectories` and the PATH loop in the new `TestArea` step.
8. **The switch write keeps the hub's file sparse and keeps the hub's own grants.** No test pins it (finding 1).
9. **`lym area start` writes the machine id before the area starts.** No test would fail if it broke (finding 2).
10. **A default path grant whose path is missing on the machine gets no rule, so the start does not fail.** No dedicated test. It is covered only implicitly: `TestArea`'s start has to succeed with defaults such as `~/.gitconfig` and `~/.config/git` absent from the rig home. I count that as covered by the broad test, so no finding.

**Narrow tests:** none found that one broad test should absorb. The new subtests in `TestGrants`, `TestEnv` and `TestServerSpawnArgv` are cheap, pure-core cases.

**Findings**

1. **MEDIUM, design.** `internal/areacli/configarea.go:98` (`writeSwitch`): no test pins that the host-shell switch write keeps the hub's file sparse.
   - The change moves `SetValues` to `SetSparse` so that template grants are not frozen into every hub's file, and so that the hub's own grants survive.
   - `TestAreaCLI/TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub` (`internal/areacli/cli_test.go:257-259`) asserts only that `enabled: false` appears.
   - No test runs the switch write over a file that already holds a hub grant, then asserts the grant survives and no default grant name was written. In `TestArea`, `addHubGrant` runs after `enableArea` (`area_test.go:580-586`), so a later switch write is never exercised over a grant.
   - Fix: in that step, write a hub grant first, run the switch write, then assert the grant is kept and the file holds no `dev-tty` key.
2. **MEDIUM, design.** `internal/areacli/area_test.go:759`: the machine-id assertion cannot fail when the start's `EnsureIdentity` step is removed.
   - It checks only that `machine.json` holds `"id"` after the start.
   - `EnsureIdentity` is also run by beam, adopt, dobby and batten verbs (`internal/beamcli/deps.go:70`, `internal/hubgeom/dobbygeom.go:153`). Any of those that the rig ran earlier would already have written the id. I did not confirm which ones the rig runs.
   - Fix: remove the id from the machine record, or start from a config dir with no record, before the area start, then assert the record holds an id afterwards.

**Tool calls**
- Grepped for tests of `ConfigAreaFromHost`/`writeSwitch` and for the ssh and machine files in the area tests: my context lacked the test-side callers.
- Read `area_test.go:1525-1580`: to see whether an existing step asserts the private-key denial.
- Read `cli_test.go:256-290`: for the switch-write test's assertions.
- Grepped hubforge and yamlengine for machine-record setup and `SetSparse` tests: to see whether the machine record exists before the start.
- Grepped `EnsureIdentity()` callers and the rig setup: to see which other verbs write the machine id.
- Greps 1–2 above were one combined call, as were 4–5; the 6th call was the `area_test.go` read.

I created no throwaway repository.
