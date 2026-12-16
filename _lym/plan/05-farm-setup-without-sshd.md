# Card 5 — farm-setup-without-sshd

**Edit:**
- `internal/gatecli#farmSetupScript`
- `internal/gatecli#renderFarmSetupScript` -> `func renderFarmSetupScript(port string, packages []string) string`
- `internal/gatecli#sshTarget`
- `internal/gatecli#parseSSHConfig`
- `internal/gatecli#farmMachine`
- `internal/gatecli#writeFarmMachineSetup` -> `func writeFarmMachineSetup(stateDir, hubPath string, target sshTarget, destination string, packages []string) (string, []string, error)`
- `internal/gatecli#updateFarmMachine`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#farmPairCmd`
- `internal/gatecli#TestRenderFarmSetupScript`
- `internal/gatecli#TestWriteFarmMachineSetup`
- `internal/gatecli#writeFarmMachineRecord`
- `internal/gatecli#sshHome` -> `func sshHome(t *testing.T) []string`
- `internal/gatecli#sshPairing`
- `internal/gatecli#TestFarmPair`
- `internal/viewcli#pairFarmMachine`
- `internal/farmserve#probeNotRoot`
- `internal/gatecli/farmdoc.go`
- `internal/lymdirs#FarmMachineRecordName`
- `docs/gate-farm.md`
- `docs/overview.md`

**Delete:**
- `internal/gatecli#sshKeyTypePattern`
- `internal/gatecli#sshKeyDataPattern`
- `internal/gatecli#sshPublicKey`
- `internal/gatecli#machineSetupKeys`
- `internal/gatecli#TestSSHPublicKey`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/gatecli#farmSetupTitle`

**After:**
- `2-peer-setup-script`
- `3-package-probe-word`

**Intent:** Take every sshd setting and every `authorized_keys` line out of the sender's farm setup script, which the peer setup script now owns (D5).

`farmSetupScript` loses its step 5 whole: the drop-in, the key lines, the removal of root's earlier key and the sshd restart.
Its other steps stay, renumbered, `openssh-server` among the packages of step 3.
The keeper window, the port proxy and the firewall rule keep `{port}`, which comes from `gate.farm.ssh` through `resolveSSHTarget`.
The closing `Ready` line says that the machine's peer setup script, run inside the distribution, opens the login.
`{authorize}`, `{aliveinterval}`, `{alivecount}` and `{alive}` go with the step.

The sender offers no key of the operator's any more, so these go:

- `sshPublicKey` and the refusal of a machine with no public key file, with `sshTarget.identityFiles`;
- the farm machine record's `key` and `keys`, which `farmMachine` drops; `internal/state` carries an older record's unknown keys across a rewrite.

`runFarmPair`'s line for an unreachable or unasked farm machine names both scripts in order:
this one on the Windows host, and then the peer setup script `lym peer approve` names, inside the distribution.
`probeNotRoot`'s way forward names the two scripts in that order too, ahead of the new pairing.

Tests:

- `TestSSHPublicKey` is dropped with the function.
- `TestRenderFarmSetupScript` keeps its checks of the steps that stay.
  In place of the key and drop-in lines it checks that the script holds no `authorized_keys`, `sshd_config` or `PermitRootLogin`.
- `TestWriteFarmMachineSetup` drops its key rows and keeps every check of packages, destinations, paired hubs and refused records.
- `TestFarmPair` checks the port and the missing token in the script, and no longer a public key.
- `sshHome` returns an empty home and the isolated ssh alone, and `sshPairing` follows it.
- `writeFarmMachineRecord` in `farmthrottle_test.go` fills no keys, which the record no longer has.
- `pairFarmMachine` in `internal/viewcli` drops the public key file it wrote only for `pair`'s demand.

The tier0 tests shrink, so they add no time.
`docs/gate-farm.md`'s list of what the setup script does, its section on moving a root-paired farm and `farmdoc.go` follow.

**ImpactSummary:** A farm machine set up anew takes no login until its peer setup script ran; one set up earlier keeps its sshd settings until then.
