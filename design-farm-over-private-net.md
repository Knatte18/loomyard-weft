# Reach the Septim farm from away over a private network such as Tailscale

`farm-over-private-net` · Note · feature, farm, docs

## Seen (2026-12-02)

The farm on Septim serves Neve only on the home network.
The operator is away from home much of the day, and that is when Septim stands idle and suits the farm best.
Neve then sits on a guest network at work, which is much slower than the home LAN, or on mobile data.
Each tier run sends the whole worktree as a tar stream (`internal/farmwire`), about 19 MB of tracked files before compression;
only the module versions the farm lacks are sent beside it.

## Idea

- Neve reaches the farm over a private network, Tailscale as the first choice:
  no open port on the home router, no dynamic DNS, no port forward from Windows into WSL2.
- The farm listens only on the private network address, and the caller names the farm by that address.
- Plain SSH with a port forward was weighed and is more work: router port, dynamic DNS, WSL2 portproxy and an SSH server open to the internet.
- Send the farm a delta instead of the whole tree: the farm keeps a clone per hub, and a run sends its base commit and the diff on top.
  That cuts a run from megabytes to kilobytes, which matters on a slow guest network and on mobile data.
- `septim-farm-trial` measures a tier run over the guest network beside the home LAN: send time and total time.
