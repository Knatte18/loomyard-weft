# Keep the closed area's grant list per machine, out of the Bolt checkout

The closed area builds its confinement rules from the hub's grant list file, `area-<hub key>.grants.yaml` in the user's lym config folder.
That file stays on the machine, so the area's hub-wide grants do not follow the hub to another machine.
The agents' tenter policy, by contrast, lives in `_tenter/` in the hub's Bolt checkout and travels with the hub.
The open question was whether the area should also read its hub-wide grants from `_tenter/`,
keeping only machine-specific values local.

This change settles it as no, and records the reason where readers of the area's config look.
No code changes.

## Why the list stays machine-local

- A process inside the area writes the whole hub, the Bolt checkout included.
  A grant list in `_tenter/` would let a process inside the area widen what the area reaches at its next start.
  That breaks the rule the area holds today: no process inside an area widens its own area's reach.
  The hub-wide `area.grants` key was retired for the same reason.
- A pull brings in whatever another machine committed to the Bolt checkout,
  so a grant one machine added would take effect on every other machine's next area start, unreviewed.
- The agents' policy in `_tenter/` is safe to share because a changed policy stops the next agent start until the operator approves it.
  The area has no such approval step, and adding one only to share the area's grants buys little:
  lym's template already carries the default grants everywhere,
  and the grants a hub adds are mostly host paths that differ between machines.

A hub that wants the same grants on several machines sets them on each with `lym config area`.

## Changes

- `docs/area-contract.md`: the grant list section states that the list stays on each machine and why.
- `pattern/PATTERN-config-layers.md`: the local-files rule states that no part of the area's grant list is read from `_tenter/`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
