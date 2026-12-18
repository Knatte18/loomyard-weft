# Card 13 — hub-drops-windows-script

**Edit:**
- `internal/gatecli#writeFarmMachineSetup` -> `func writeFarmMachineSetup(stateDir, hubPath string, target sshTarget, destination string, packages []string) error`
- `internal/gatecli#updateFarmMachine` -> `func updateFarmMachine(dir string, change func(*farmMachine)) error`
- `internal/gatecli#farmMachine`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#errFarmKeyRefused`
- `internal/gatecli#farmPairCmd`
- `internal/gatecli#farmLackingNotice`
- `internal/gatecli#farmLackingWarning`
- `internal/gatecli#TestWriteFarmMachineSetup`
- `internal/gatecli#TestFarmLackingWarning`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli/doc.go`
- `internal/gatecli/farmdoc.go`
- `internal/gateslot/template.yaml`
- `internal/gateslot/doc.go`
- `internal/lymdirs/doc.go`
- `internal/gateslot#FarmConfig`
- `internal/langtable#Farm`
- `lymnet/farmserve#language.systemPackages`

**Delete:**
- `internal/gatecli#renderFarmSetupScript`
- `internal/gatecli#encodePowerShellCommand`
- `internal/gatecli#farmSetupScript`
- `internal/gatecli#farmPointPortCommand`
- `internal/gatecli#farmKeeperCommand`
- `internal/gatecli#farmKeeperHoldArgs`
- `internal/gatecli#farmKeeperLog`
- `internal/gatecli#farmHubRecords`
- `internal/gatecli#farmWatchTitle`
- `internal/gatecli#farmSetupTitle`
- `internal/gatecli#machineSetupPackages`
- `internal/gatecli#TestRenderFarmSetupScript`
- `internal/lymdirs#FarmSetupScriptName`

**Uses:**
- `internal/gatecli#TestAnOwnUserRunnerTakesRunsOverThePeerLink`
- `internal/langtable/doc.go`

**After:**
- `4-root-step-scripts`
- `10-peer-start-verb`

**Intent:** D9: the hub side stops writing the Windows script; the farm machine's own `lym` writes it, and the `packages` word's line names the farm machine's root step.

`updateFarmMachine` keeps the farm machine record (destination and each hub's packages), which `pairedFarmDestination` and the throttle still read, and writes no script; `writeFarmMachineSetup` records the pairing and returns only its error.
`machineSetupPackages`, `renderFarmSetupScript`, the script's PowerShell constants, its titles, `encodePowerShellCommand` (its copy now lives in `peerengine`) and `lymdirs.FarmSetupScriptName` go; the opening comments of `farmssh.go` and `farmmachine.go` drop the script.
`runFarmPair` names no script: a farm machine that does not answer or refuses the key gets the line to run `lym peer start` in its distribution, which prints each root step it lacks, the Windows script among them on WSL, after both machines approve each other;
one that lacks a hub's package gets the line naming the packages and that machine's root step, `sudo apt-get install --no-install-recommends <packages>` in its distribution, since in this part no root step of the farm machine's `lym` installs a hub's packages (an approval carries them only with D13);
its `startsOnce` wording for a refused key says both machines approve each other, which now authorizes the key, in place of the peer setup script authorizing it, and `errFarmKeyRefused`'s doc comment says the same;
its envelope drops `setup_script`, and its refusals drop the script path.
`farmLackingNotice` drops `SetupScript`, and `farmLackingWarning` names the same `apt-get install` root step on the farm machine in place of the script; a notice an earlier build wrote decodes with the field unread.
`farmPairCmd`'s `Short` and `Long`, the package doc's and `farmdoc.go`'s passages and the `ssh` and `packages` comments of the gate template stop saying pair writes a setup script.
The package docs of `gateslot` and `lymdirs` say the hub keeps the farm machine record alone, and `gateslot`'s line on the `packages` key names the farm machine's root step.
The other comments saying the farm machine's setup script installs a hub's or a language's packages (`FarmConfig.Packages`, `Farm.SystemPackages`, `language.systemPackages`) name that root step too, and the header of `pair.go` drops the script.
Searched with `grep -rn "lymfarm-setup\|setup script\|farmSetupTitle\|setupScript" internal/gatecli internal/gateslot internal/lymdirs`.

Tests: `TestRenderFarmSetupScript` (tier0) is deleted: the Windows script's test is now peerengine's root-step test.
`TestWriteFarmMachineSetup` (tier0) keeps its record checks and drops the script's; `TestFarmLackingWarning` (tier0) wants the warning naming the `apt-get install` step with the packages;
`TestFarmPair` (tier1) wants no script file, the unreachable line naming `lym peer start` and the lacking line naming the `apt-get install` step, keeping its other checks.
`TestAnOwnUserRunnerTakesRunsOverThePeerLink` asserts no `setup script` in the pair output, which still holds.

**ImpactSummary:** Hub-side script rendering and its constants leave gatecli; the pair verb's output loses one field and changes two lines; lymdirs loses one name; the throttle's record use is unchanged.
