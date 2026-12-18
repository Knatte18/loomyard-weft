# Card 4 — root-step-scripts

**Create:**
- `plan:lymnet/netdirs#WindowsSetupScriptName` -> `const WindowsSetupScriptName = "lym-farm-setup.cmd"`
- `plan:lymnet/netdirs#FarmKeysName` -> `const FarmKeysName = "keys"`
- `plan:lymnet/netdirs#PeerDiscoveryPort` -> `const PeerDiscoveryPort = 42099`
- `plan:lymnet/peerengine#WindowsSetupRevision` -> `const WindowsSetupRevision = 1`
- `plan:lymnet/peerengine#RootSteps` -> `type RootSteps struct`
- `plan:lymnet/peerengine#RootStepScripts` -> `type RootStepScripts struct`
- `plan:lymnet/peerengine#WriteRootSteps` -> `func WriteRootSteps(dirs Dirs, steps RootSteps) (RootStepScripts, error)`
- `plan:lymnet/peerengine#Dirs.WindowsSetupScriptPath` -> `func (d Dirs) WindowsSetupScriptPath() string`
- `plan:lymnet/peerengine#keysWrapperScript` -> `func keysWrapperScript(installDir string) string`
- `plan:lymnet/peerengine#renderWindowsSetupScript` -> `func renderWindowsSetupScript(dirs Dirs, steps RootSteps) string`
- `plan:lymnet/peerengine#encodePowerShellCommand` -> `func encodePowerShellCommand(command string) string`
- `plan:lymnet/peerengine#farmBasePackages` -> `var farmBasePackages = []string{"openssh-server", "git", "tmux"}`
- `plan:lymnet/peerengine#farmLogonTask` -> `const farmLogonTask = "lym farm logon"`
- `plan:lymnet/peerengine#farmLogonLog` -> `const farmLogonLog = "lymfarm\\logon.log"`
- `plan:lymnet/peerengine_test#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` -> `func TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot(t *testing.T)`
- `plan:lymnet/peerengine_test#TestThePeerSetupScriptPassesTheShellSyntaxCheck` -> `func TestThePeerSetupScriptPassesTheShellSyntaxCheck(t *testing.T)`

**Edit:**
- `lymnet/peerengine#renderSetupScript` -> `func renderSetupScript(dirs Dirs, steps RootSteps) (string, error)`
- `lymnet/peerengine#sshdDropInText`
- `lymnet/peerengine#Dirs`
- `lymnet/peerengine#Dirs.SetupScriptPath`
- `lymnet/peerengine#OfferRequest`
- `lymnet/peerengine#MakeOffer`
- `lymnet/peerengine#storeSetupDestination`
- `lymnet/peerengine#Approve`
- `lymnet/peerengine#Revoke`
- `lymnet/peerengine#SetKeptOff`
- `lymnet/peerengine#SetServing`
- `lymnet/peerengine_test#TestPolicyFileFollowsEveryChange`
- `lymnet/netdirs#PeerSetupScriptName`
- `lymnet/testkit/farmkit#SetupSSHD` -> `func SetupSSHD(t testing.TB, dirs peerengine.Dirs) (settings, keysCommand, login string)`
- `lymnet/testkit/farmstart#SSHD`
- `lymnet/testkit/farmstart#StartSSHD`
- `lymnet/testkit/farmstart#buildRoot`
- `lymnet/farmserve_test#TestAPeersLoginIsHeldToItsForcedCommandAndPorts`
- `lymnet/peerengine#LoginScript`
- `pattern/PATTERN-daemon-wakeups.md`
- `pattern/PATTERN-lym-files.md`
- `lymnet/peerengine/doc.go`
- `lymnet/testkit/farmstart/doc.go`

**Delete:**
- `lymnet/peerengine#writeSetupScript`
- `lymnet/peerengine#authorizedKeysText`
- `lymnet/peerengine_test#TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts`
- `lymnet/peerengine_test#approveWithKeySuffix`

**Uses:**
- `lymnet/peerengine#installServerScript`
- `lymnet/farmserve_test#loginMachine`
- `lymnet/farmserve_test#loginOffer`
- `plan:lymnet/peerengine#PeerSetupRevision`
- `plan:lymnet/peerengine#FarmKeysMode`

**After:**
- `1-parked-ports-by-boot`
- `3-keys-farm-mode`

**Intent:** D9: both root steps are written by the farm machine's own `lym`, carry no peer or hub data, run once per machine, and never run a file the farm user can write as root; D8: the peer setup script installs the keys command.

`WriteRootSteps` writes the root-step scripts a machine needs into the peers directory and returns their paths in `RootStepScripts` (`Peer`, `Windows`, each empty when not written).
`RootSteps` carries `Port` (the SSH port), `FarmUser` (write the peer setup script), `WSL` and `Distro` (write the Windows script for that distribution), `User` (the operator's login name), `Packages` (OS packages beyond `farmBasePackages` an approval names; empty in this part, see the overview),
and `HubRecords` and `HubPathKey`, the shell pattern of the hub machine records in the distribution and the key a hub's path has in them, which the `lymfarm watch` step greps.
lymnet imports no lym package (PATTERN-network-module), so the caller fills those two from lym's own names, `standalonestate`'s, `lymdirs.HubsDirName` and `hubregistry`'s, and the script never spells a copy of them;
with either empty the step skips its hub check and keeps the window open.
It refuses a call without `Dirs.Lym` or a port from 1 to 65535, naming the missing field as a wiring fault.
The peer setup script goes to `SetupScriptPath()` (mode 0600, as today, and `setupScriptMode`'s comment now gives the reason it still holds: root runs the script, so it stays the operator's own) and the Windows script to `WindowsSetupScriptPath()`, `netdirs.WindowsSetupScriptName` in the peers directory, a name an earlier script's task cleanup, which matches `lymfarm-setup.cmd`, never matches.

The verbs stop writing scripts: `Approve`, `Revoke`, `SetKeptOff`, `SetServing` and `storeSetupDestination` no longer call `writeSetupScript`, which is deleted with `authorizedKeysText` (the keys mode's `KeyLines` replaced it).
So an approval, revoke, keep-off or serve rewrites no `authorized_keys` and no setup script; `MakeOffer` and `OfferRequest` no longer say an offer rewrites the script.

The peer setup script, `renderSetupScript`, in order:
refuses when not root, without `runuser`, without the farm user (naming, on WSL, the Windows script, and elsewhere `useradd --create-home --shell /bin/bash lymfarm` as root) and without the operator's `lym` (naming `lym peer start` from the lym to install, which writes this script again, in place of today's any peer verb);
installs whichever of `farmBasePackages` and `steps.Packages` dpkg does not hold, with `apt-get`;
makes the policy directory for the operator as today, writing no policy, and the farm user's install and status directories;
installs the operator's `lym` as the farm user's server, through `runuser -u lymfarm` and `installServerScript`, as today;
writes, root-owned and 0755 in `netdirs.FarmLoginDir`, the login (`LoginScript`) and the keys wrapper (`keysWrapperScript`, at `FarmKeysName`);
checks as the farm user that the keys mode answers: `runuser -u lymfarm -- <wrapper> lymfarm`, and on failure refuses before any sshd setting changes, naming the farm user's `lym` and `lym peer start` on this machine, which writes the policy anew;
leaves the farm user's `.ssh` root-owned 0755 and its `authorized_keys` empty, root-owned and 0644;
removes the key an earlier setup authorized for root, as today;
writes the drop-in, `sshdDropInText`, whose lines today's are followed by `Match User lymfarm`, `AuthorizedKeysCommand <wrapper> %u` and `AuthorizedKeysCommandUser lymfarm`;
checks `sshd -t`, restarts sshd and checks the port, as today;
and last writes the peer setup record (revision `PeerSetupRevision`, the boot id, the port).
`keysWrapperScript` is `#!/bin/sh`, then an exit 0 with no output unless `$1` is `lymfarm`, then `exec <installDir>/lym farm keys "$1"`; sshd runs it as the farm user, so the farm user's `lym` never runs as root.
The script holds no policy and no peer key, and it executes no path under `netdirs.FarmInstallDir` as root: each command there runs behind `runuser -u lymfarm`, and the server binary is only read as root, as the install's stdin.

The Windows script, `renderWindowsSetupScript`, takes today's farm setup script of `internal/gatecli` with its point-port and keeper commands, adapted, and `encodePowerShellCommand` moves here with it; it holds no hub origin and no package.
It asks for administrator rights; keeps `.wslconfig` and `wsl.conf` settings and creates the farm user, its directories and RAM root, as today, but installs no package;
removes the tasks earlier setups registered: every task whose action runs a `lymfarm-setup.cmd`, and the boot task `lymfarm SSH` with the keeper an earlier run left;
registers one task, `lym farm logon` (`farmLogonTask`), through `Register-ScheduledTask` with the operator's logon as trigger, an interactive principal (`-LogonType Interactive`) and `-RunLevel Highest`;
then runs the task's steps once itself, turns hibernation off, keeps the `lymfarm watch` window as today over `HubRecords` and `HubPathKey`,
writes the Windows setup record (revision `WindowsSetupRevision`, the port) into `netdirs.FarmSetupRecordDir` through `wsl -u root` only when no earlier step failed, so a run that ends `Setup failed` leaves the script named as lacking,
and ends by running `lym peer start` in the distribution as the operator's user: `wsl.exe -d <distro> -u <user> -e <Dirs.Lym> peer start`.
The logon task's steps, an encoded PowerShell command, in which every `wsl.exe` call passes `-u <user>`, the operator's user, since a call without `-u` runs the distribution's default user, which may be root:
open the minimized window titled `lymfarm SSH` that runs `wsl.exe -d <distro> -u <user> -e sleep infinity`, unless one is open;
read WSL's address with `wsl.exe -d <distro> -u <user> -e hostname -I`;
point the SSH port, listening on every address as today, at it and refresh its firewall rule;
and, once the SSH port is up, read the host's tailnet address with `tailscale ip -4`, retrying for up to ten minutes and skipping on a host with no `tailscale`, then point `netdirs.PeerDiscoveryPort`, listening on that address alone, at WSL with a firewall rule scoped to that address.
The task runs nothing in the distribution as root.
It appends each failed step's error, with its time, to `farmLogonLog` under the ProgramData directory, as today's keeper does to its log, so a farm unreachable after a logon leaves a line to read before the operator runs `lym-farm-setup.cmd` again.
Line endings are Windows'.

`LoginScript`'s refusal on a machine that trusts no release key names `lym machine release trust`, then `lym peer start` on this machine and the peer setup script it prints, since only `lym peer start` writes the script anew with the trusted key; a rerun of the old script would reinstall the refusing login.

The daemon-wakeups background's entry for the `lymfarm watch` window's retry moves from `internal/gatecli/farmssh.go` to the Windows script `peerengine` renders, and it gains the logon task's retry of the tailnet read: it tries again after each failure for up to ten minutes, and spawns one `tailscale` per try.

`netdirs.PeerDiscoveryPort` is the port D12's discovery listens on; this part only proxies it.

The lym-files background's list of the peers directory's files gains the Windows script, `netdirs.WindowsSetupScriptName`.

Test infrastructure: `farmstart.SSHD` gains `KeysCommand`, which `StartSSHD` writes root-owned and 0755 at `netdirs.FarmLoginDir/FarmKeysName`.
sshd(8) refuses an `AuthorizedKeysCommand` whose path or any directory above it is not owned by root, and the container's `/usr` is a bind of the host's, which the user namespace shows as unmapped;
so `buildRoot` makes `/usr` a tmpfs of the container's root and binds the host's `/usr` subdirectories into it, leaving the login directory's tmpfs as today.
`farmkit.SetupSSHD` reads the drop-in, the keys wrapper and the login out of the peer setup script that `WriteRootSteps` wrote, the authorized keys no longer.

Tests:
`TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`, tier0 in `lymnet/peerengine/peerengine_test.go`, about 0.2 s: from a record with two approved peers, `WriteRootSteps` with `FarmUser` and `WSL` set; the peer setup script file has mode 0600 and holds neither peer's name nor key and no policy text, holds the drop-in's `Match User lymfarm`, `AuthorizedKeysCommand /usr/local/lib/lymfarm/keys %u` and `AuthorizedKeysCommandUser lymfarm` lines, runs the wrapper check before it writes the drop-in,
writes the farm user's `authorized_keys` empty, `chown root:root` and `chmod 0644`,
installs the operator's `lym` through `runuser -u lymfarm -- sh -c … < '<lym>'` with the `lym` path, which holds a quote, quoted as one word,
and runs no program under `/var/lib/lymfarm/` as root: with the quoted payloads the script writes through `printf` cut away, no word starting `/var/lib/lymfarm/` stands in command position (a line's first word, or the word after `exec`, `sh`, `;`, `&&`, `||` or `|`) on a line that does not open with `runuser -u lymfarm`
(the login and the wrapper name `/var/lib/lymfarm/lym` inside such payloads, which root only writes);
the Windows script holds no origin and no package name, registers `lym farm logon` and no other task, removes tasks running `lymfarm-setup.cmd` and the task `lymfarm SSH`, writes its setup record only behind the no-failure check, ends with the `peer start` line as the operator's user,
and its decoded logon command points both ports, the discovery port with the tailnet address as listen address, and passes `-u <user>` on every `wsl.exe` call.
`TestThePeerSetupScriptPassesTheShellSyntaxCheck`, tier1, takes the deleted test's place in `lymnet/peerengine/setup_integration_test.go`: `sh -n` over a written peer setup script whose `lym` path holds a quote.
`TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts` is deleted with its helper `approveWithKeySuffix`, the file's only test and helper: its key-line and offer-junk checks are `KeyLines`' test, its script checks the tier0 test above and its `sh -n` the new tier1 one.
`TestPolicyFileFollowsEveryChange` adds that no verb writes a file at `SetupScriptPath()` and none writes under the setup record directory.
`TestAPeersLoginIsHeldToItsForcedCommandAndPorts`, tier1, starts sshd with the drop-in, the wrapper and the login of the written script, an empty `AuthorizedKeys` and the policy copied in, and keeps every check it has, now through the keys command: the port word, the refused shell command, the held forward on an approved port, the refused forward on another, the refused unnamed key.
It adds: the approved key logging in as another account, `nobody`, is refused, the criterion's login as another user; the row fails only when both the `Match User` block and the wrapper's user check break, since each alone refuses, and so holds the pair as defence in depth;
and the logins it makes succeed although the keys mode refuses root, which holds that sshd runs the keys command as the farm user.

`peerengine`'s `doc.go` says the script is written by `lym peer start` alone and what it installs; `farmstart`'s names the keys command.

**ImpactSummary:** The peer setup script is rewritten and the Windows script added in lymnet, the four record verbs lose their script write, and the sshd test kit and its one login test follow; gatecli still holds its own Windows script until the hub-side card.
