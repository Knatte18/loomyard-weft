# Set up a gate farm with one script and start it over SSH

Setting up SSH access to a farm machine running WSL2 took many manual steps in WSL and an administrator PowerShell.
Under NAT the port proxy also went stale after each reboot, and WSL shut its VM down when idle.
Now the operator runs one generated script on the farm machine, and lym starts `lymfarm` there over SSH.

## What changes

- `lym gate farm pair --ssh ssh://root@<farm machine>:<port>` writes the new `gate.farm.ssh` machine-layer key,
  writes `.lym/farm/lymfarm-setup.cmd` in the hub, starts the listener and starts the farm over SSH.
  It no longer prints a PowerShell command to paste, and no desktop shortcut is created.
- The setup script is run once on the farm machine.
  It configures WSL and sshd, authorizes the hub machine's public key for root, keeps the distribution running,
  maintains the port proxy and firewall rule, turns hibernation off and registers itself as an elevated logon task.
  [docs/gate-farm.md](docs/gate-farm.md) lists its steps.
- `lym gate farm start` is new.
  It writes the hub's start script on the farm machine and starts it, unless a farm is already connected.
- A `lym gate test` call that may send tier runs to the farm runs that start detached while no farm is connected,
  at most once a minute.
  It starts nothing while `gate.farm.ssh` is empty, or while the listener drains or waits for a lost farm to dial again.
- `lymfarm` and the start script no longer wait for a key before exiting on a failure.
  A start over SSH logs to `/var/lib/lymfarm/start-<hub>.log` in the distribution.
- Messages that told the operator to paste a command or open the shortcut now name the SSH-based way forward.

## Design decisions

- The setup script holds the public key and never the farm token, so it can be copied over any channel.
  The token travels only on the SSH connection's stdin, into the start script.
- The SSH destination must log in as root, and an identity file `ssh` offers there needs a `.pub` file beside it.
  `--ssh` is written only after both checks pass.
- SSH runs in batch mode and accepts a host key it has not seen before; a changed key is refused.
- An unreachable farm machine does not fail `pair`: later gate calls start the farm.
  A changed host key, a refused key or a failed remote start does fail it.
- The setup script adds missing `.wslconfig` and `/etc/wsl.conf` settings and leaves present ones alone.
  The server's start probe catches some wrong values, such as swap, mirrored networking, a mounted Windows drive
  or interop left on, but not a wrong `vmIdleTimeout`.
  It keeps NAT networking and repoints the port proxy at WSL's current address on each run.
- Other users' password login stays as the distribution's sshd sets it, and the opened port reaches it.
- The detached starter registers as the new hub-wide `farm-starter` process role,
  so ending a subject's processes leaves it running.

## To check by hand

- Run the generated setup script on a Windows farm machine.
  The tests check its text, such as the public key, the SSH port, the absence of the farm token and the line endings;
  none executes it.
  Check that it ends with `Ready`, that `ssh <destination>` answers, and that it still answers after a reboot and logon.
- On a machine already set up by hand, look for an older logon task, keeper window or firewall rule.
  For an earlier port, the script removes only firewall rules named `lymfarm SSH <port>` and their port proxies.
- Start a farm over real SSH with `lym gate farm pair` or `lym gate farm start`, and confirm it connects to the listener.
  The tests run the start program in a local `bash` and point `pair` at a port where nothing listens.
- A hub paired earlier has no `gate.farm.ssh`; run `lym gate farm pair --ssh ...` once for it.

## Merge danger

**Door:** one-way
**Blast radius:** gatecli

A revert leaves the `farm.ssh` key that `pair --ssh` wrote to the machine override,
and a build without the key refuses to load that gate config.
Run `lym config gate --layer machine --unset farm.ssh` on each paired hub before the older build runs.
The setup script's changes on the farm machine also stay after a revert.
