# Start the gate farm over SSH, with one setup script on the farm machine

Setting up a Windows/WSL2 farm machine took many manual steps in an elevated PowerShell and a root WSL shell.
Under NAT networking, WSL's address changes at every restart, so a hand-made port proxy stops working after a reboot.
WSL also shuts its VM down soon after its last process ends.
With this change the operator runs one script on the farm machine once.
lym on the hub's machine does everything else over SSH, including starting the farm server.

## What changes

- **`gate.farm.ssh`** (new machine key): the SSH destination of the farm machine's distribution as root, such as `ssh://root@farm.lan:2222`.
  Loading the config refuses a value that ssh would read as an option, or one that holds a space or control character.
  The way forward unsets the key.
- **`lym gate farm pair [--ssh <destination>]`** no longer prints a PowerShell command to paste or creates a desktop shortcut.
  `--ssh` writes `gate.farm.ssh`.
  The verb resolves the destination with `ssh -G` and refuses a user other than root.
  It takes the public key of the first identity file ssh offers that has a `.pub` beside it.
  It then writes `.lym/farm/lymfarm-setup.cmd` in the hub, prints the file's path, and starts the farm over SSH.
  If the farm machine does not answer yet, the verb says so and still succeeds.
- **The setup script** asks for elevation and registers itself as the logon task `lymfarm SSH`, so a reboot needs no click.
  It does the rest of the setup in WSL and Windows:
  - adds missing `.wslconfig` keys (`networkingMode=nat`, `vmIdleTimeout=-1`, `swap=0`) and missing `wsl.conf` settings (systemd, `[automount]`, `[interop]`), restarting WSL when either file changed;
  - runs sshd on the destination's port, with root login by key only, and authorizes the hub machine's key;
  - keeps the distribution alive in a minimized `lymfarm SSH` window;
  - points the port at WSL's current NAT address and opens it in the firewall;
  - turns hibernation off.

  It holds only the public key, never the farm token.
- **`lym gate farm start`** (new) runs one SSH session that writes the hub's start script under `/var/lib/lymfarm` and starts it with `setsid`.
  The script's output goes to `start-<hub>.log` beside it.
  The pairing travels only on that session's stdin.
  The existing start script installs or updates `lymfarm`: it runs the installed server once its probe passes, and otherwise fetches the server from the listener by SHA-256.
  If a farm server is already running, it hands that server the pairing.
  `start` does nothing while a farm is connected.
  It holds a start lock, so concurrent starts run once, and registers itself under the new hub role `runproc.RoleFarmStarter`, which a subject's process end leaves alone.
- **Gate calls** that may send tier runs to the farm start `lym gate farm start` detached.
  They do this when the listener is live, holds no farm, is not draining, is not waiting for a lost farm to redial, and no start has run in the last minute.
  The start time is recorded in `.lym/farm/start.at`, and the start's output goes to `.lym/farm/start.log`.
  A farm machine that is off never slows a gate call.
- Farm messages that told the operator to open the shortcut or paste a fresh pair command now name `lym gate farm start` or `lym gate farm pair`.
  `farmwire.WSLAsRoot` is removed.
- `docs/gate-farm.md` is rewritten around the setup script and the SSH start.
  The package docs of `gatecli` and `gateslot`, and `docs/overview.md`, describe the new key and verbs.

## Design decisions

- The SSH route replaces the PowerShell paste and the desktop shortcut entirely, so pair needs `gate.farm.ssh`.
- lym does not copy `lymfarm` over SSH.
  Installs and updates go through the start script's bootstrap fetch and the listener's update on connect, which the farm already uses.
- A gate call never waits for the farm it starts.
  The farm machine may be off, and an SSH connect to it can take up to its connect bound.
  Tier runs placed before the farm connects run on the hub's machine, and later runs see the connected farm as before.
- ssh runs in batch mode, with a 10-second connect bound and `StrictHostKeyChecking=accept-new`.
  So the first connection trusts the farm's host key.
- The setup script adds a missing setting and never changes one that is present.
  The farm's start probe already names a wrong value.
  `memory` and `guiApplications` in `.wslconfig` are left to the operator.
- On a farm machine set up by an earlier hand-written script, that script's logon task, keeper window and port proxy stay alongside the new ones.
  They do no harm, and the operator can delete them.

## Tests

- `gateslot`: config rows for `gate.farm.ssh`: decoded as written, and refused as an option or with a space.
- `gatecli` (tier0): `TestParseSSHConfig`, `TestSSHPublicKey` (first identity with a key wins, malformed and missing keys skipped, none refused naming `ssh-keygen`), `TestRenderFarmSetupScript` (key, port, task name, CRLF endings, no placeholder left) and `TestFarmStartDue` (one row per condition).
  `TestRenderPairCommand` is removed along with the command it covered.
- `gatecli` (tier1): `TestFarmPair` runs pair with `--ssh` against a loopback port where nothing listens, under a home directory that holds a public key.
  It checks the written key, the setup script's key and port, that the script holds no token, and that the farm machine is reported unreachable.
  A new `TestStartScript` subtest pipes the SSH start program into local bash, as SSH does.
  It checks that the started script runs detached and writes its stop to the log.
- `runproc`: the farm starter is spared by a subject's process end.
- `farmserve` and `farmlisten`: the reworded way-forward rows.

No test connects to a real farm machine, and the Windows side of the setup script runs only on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** farm
