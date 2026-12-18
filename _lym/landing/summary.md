# Add `lym peer start`, an sshd keys command and once-only farm root steps

## What changes

A farm machine now needs its root steps once, not once per approval, and it comes back after a reboot.

- **sshd asks `lym` for the farm user's keys.**
  A new `keys` farm mode prints one key line per approved peer: `restrict`, the peer's `permitlisten` ports and the forced command `lym farm entry <peer>`.
  sshd runs it through a root-owned wrapper named by an `AuthorizedKeysCommand` in a `Match User` drop-in for the farm user alone, and the command runs as the farm user, never as root.
  The wrapper prints nothing for any other login user.
  The farm user's `authorized_keys` stays empty and root-owned; own-user mode still writes its link line into the operator's own `authorized_keys`.
- **The policy is the login allow-list.**
  Each policy peer carries its public key.
  The policy lives in a directory the root step gives to the operator, readable by the farm user.
  `lym peer approve`, `revoke`, `serve` and `keep-off` write it directly.
  Where the root step has not run, the change stays in the peer record and the verb names `lym peer start`.
  `lym peer start` and the peer service copy the record to the policy whenever the two differ.
- **Revoked ports are parked by boot.**
  A revoke or a narrowing approval parks the dropped ports.
  An entry records the boot id it was made in, read from `/proc/sys/kernel/random/boot_id`, and is freed once the drop-in's root step has run and the current boot differs from both the entry's boot and the root step's.
  An approval that changes an approved peer's public key revokes the old key: all its earlier ports are parked and every hub gets new ports.
  The old `setup-applied` file and the entries' setup revisions are no longer read.
  When no port is free, the refusal names the steps that free one.
- **The entry's `forward` word rechecks the policy each minute** and ends when the peer's ports there changed, so a revoked peer's session ends within a minute.
- **The farm machine writes both root steps.**
  The Windows script is now `lym-farm-setup.cmd`, carries no hub data, and the hub side no longer writes it.
  Its last step runs `lym peer start` in the distribution as the operator's user.
  The peer setup script installs the operator's `lym` as the farm user's server and checks that the keys mode answers before it writes the drop-in, so an older farm user's `lym` never locks peers out.
  It carries the sshd port, no policy and no key, and records the boot it ran in.
  The setup revision lives in a new file; it rises only when a root step itself changes.
  A script reruns only for a new revision, a missing approved package or a changed SSH port.
- **A farm comes back after a reboot.**
  On Windows the farm script registers one logon task, `lym farm logon`, which opens the `lymfarm SSH` window, repoints the SSH and discovery ports at WSL's current address and refreshes their firewall rules.
  The discovery port listens on the tailnet address alone.
  On a systemd machine `lym peer start` writes and enables user units for the peer service (`Restart=always`) and, in own-user mode, the farm server (`Restart=on-failure` with `RestartPreventExitStatus=` for a failed start probe and an already-running server), and enables lingering.
  Once a unit exists, `lym peer start` and `lym machine start` start the process only through it.
- **`lym peer start` is the one start step.**
  It records the serving mode and the SSH port (the `--ssh-port` value, else the recorded one, else 2222 in a WSL distribution with a farm user or with neither a farm user nor a mode, else 22), writes the units and the peer setup script, starts the peer service and the own-user farm server, and prints each root step still missing with its command.
  A WSL distribution with neither a farm user nor a mode records no mode, starts nothing and prints the Windows script.
  It runs under a strand, refuses inside a tent, and never changes a recorded mode or `serve off`.
  `lym machine start` starts the peer service too once `lym peer start` has.
- **A new peer service farm mode** runs the policy sync under that unit.
- The offer's SSH destination uses the farm user, the recorded port and `lym peer offer` needs no `--ssh`.
- `docs/gate-farm.md` and the farm patterns drop the per-approval reruns, the hub-side Windows script and the start by hand.

## Design notes

- The farm user cannot write the policy, so a compromised farm user can only make its own `lym` print key lines for its own account.
- A parked port waits for the next boot after its revoke and after the drop-in's root step; a rerun of a root step records its own boot, which only parks a port longer.
- `permitlisten` is checked when a forward is requested, so an `ssh -N -R` connection keeps its listener until the boot ends it, whatever the policy says later.
- Windows and WSL parts were not exercised on a Windows host.

## To check by hand

- Windows host: whether the `lym farm logon` task sets the port proxy with no prompt, run once at logon with highest privileges.
  Where it cannot, a hub's farm call finds the farm unreachable until `lym-farm-setup.cmd` runs again as administrator.
- Windows host: that `wsl --shutdown` gives the distribution a new boot id, which frees parked ports; the code relies on WSL 2 restarting its VM's kernel.
- That sshd keeps a forward it granted after the keys command stops printing the key, which follows from the per-request `permitlisten` check; the integration test runs against a containerised sshd, not a production one.
- A farm-user machine that rebooted to the sign-in screen serves nothing until the operator signs in.
- A machine where lingering is refused names `loginctl enable-linger <user>` as a root step.
- Known limitations to check:
  - `docs/gate-farm.md` claims the peer setup script installs language packages; check it against the script.
  - The lingering step fails for a user who is not logged in and not lingering.
  - The own-user walkthrough in the docs lacks the `lym peer start` step.
  - An own-user WSL distribution is told it lacks the Windows script.
  - Under PowerShell 5.1, stderr from `tailscale` ends the logon task's ten-minute retry of the tailnet address read.
  - The documented setup order lets an offer come before `lym peer start`.
  - The printed root step for the Windows script does not name the script's path in every case.
  - The Windows script's test no longer checks some of its rendered text.
  - The way forward that names `wsl --shutdown` leaves the farm down until the logon task runs again.
  - WSL is undetected when the distribution's environment variable is absent.

## Merge danger

**Door:** one-way
**Blast radius:** farm
