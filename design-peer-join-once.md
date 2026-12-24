# One join per machine: keep the approved role until the setup scripts have run

`peer-join-once` · Task · bug, farm · running · Code-Burler-Review

## What was seen

On 2026-12-24 Septim, a Windows machine with a farm user, moved from the old pairing to `lym peer join`.

- `lym peer join --farm-for all` got its yes, wrote the two setup scripts and gave the machine no role.
  It then asked for the same join again after the scripts (`internal/peercli/join.go`, "this machine has no role yet").
- Until the second join, the window `lym farm - keep open` said that the farm is not running, without naming the join as the missing step.
- `.wslconfig` held `memory=32GB`, which the operator had chosen.
  `lym-farm-setup.cmd` raises such a value to the host's memory less 8 GB, 53 GB here, and restarts WSL.

## Workaround used

- The operator ran the same join a second time.
- `.wslconfig` now holds `memory=34359738368`, the same 32 GB in bytes. The script cannot read that value and leaves it.

## Expected

The operator approves a machine once, and everything after that happens by itself, as in a peer to peer network:

- One join records the approved role at once.
  The role takes effect, and the peer service starts, when the setup scripts have run; no second join is asked for.
- The farm window names the step that is missing.
- The setup script keeps a memory value the operator set, and says what the farm would like instead.
