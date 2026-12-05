# Pair and start the farm without root SSH on the farm machine

`farm-ssh-without-root` · Task · enhancement, farm, gate · draft

Depends on: [`farmserve-update-grant-flake`](design-farmserve-update-grant-flake.md), [`language-table-farm`](design-language-table-farm.md), [`language-table-gate`](design-language-table-gate.md), [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md), [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md)

## Seen (2026-12-05, on septim)

The farm setup authorizes the hub machine's key for root on the farm distribution's sshd (`docs/gate-farm.md`),
and `lym gate farm pair` and `lym gate farm start` work over that root login.
Root in a WSL2 distribution can mount any Windows drive with drvfs and turn interop back on in `/etc/wsl.conf`,
so root there reaches the Windows files.
Every process on the hub machine that can read the SSH key gets that root, every agent session included.
The orch mounted `C:\Code` read-only on septim over that login with no further grant.

## Decision (operator, 2026-12-05)

The farm must not need a root login from the hub.
The hub reaches the farm machine only as an unprivileged farm user of its own, and its key is never authorized for root.

## Design

- What needs root is done once, on the farm machine, by the operator's own setup script, never over the hub's SSH:
  installing `openssh-server`, creating the farm user, and making the RAM root,
  for example as a tmpfs line in `/etc/fstab` owned by the farm user, so it is mounted at every start of the distribution.
- `lymfarm` runs as the farm user.
  Each run's namespaces come from an unprivileged user namespace (`CLONE_NEWUSER`, which `internal/farmserve/launch_linux.go` already takes on one path),
  so the per-run proc, tmpfs and bind mounts in `internal/farmserve/namespace_linux.go` need no root.
- The hub's key is authorized only for the farm user, with `restrict` and, where the verbs allow it, `from="<hub machine address>"`.
- `lym gate farm pair --ssh` and `lym gate farm start` work against `ssh://<farm user>@<host>:<port>`,
  and refuse a destination whose user is `root`, naming the farm user as the way forward.
- The farm's start probes refuse to start when `lymfarm` runs as root.
- `docs/gate-farm.md` describes the new setup and how to move an existing root-paired farm to it.

## Open for the run

Find every other place the farm's start, update or upkeep needs root today, such as stopping the server, the build store or the slot cgroups,
and give each an unprivileged way or a step in the operator's setup script.
When one cannot be made unprivileged, the run stops and says so.

## Switch-over

Moving septim to the new setup is the operator's step after the landing: re-run the setup script there and re-pair from Neve.
