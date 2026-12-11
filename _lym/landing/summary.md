# Keep the closed area's grant list on each machine, out of Bolt

The closed area builds its ruleset from the machine-local `~/.config/lym/area-<hub key>.grants.yaml`,
so its grants do not follow the hub to another machine.
This change settles that this is intended, and documents why:
the list stays on each machine and is never read from the hub's `_tenter/` folder in the Bolt checkout.

`docs/area-contract.md` and `pattern/PATTERN-config-layers.md` now state the rule and its reason.
A process inside the area writes the whole hub, the Bolt checkout included,
and a pull brings in what another machine committed there.
A grant list kept in `_tenter/` would let either widen what the area reaches at its next start,
and the area has no approval step like the one that holds back a changed agents' policy.
A hub that wants the same grants on several machines sets them with `lym config area` on each.

The change is documentation only; `internal/areaengine` is unchanged.

## To check by hand

- Confirm that `internal/areaengine` reads no grant from `_tenter/`,
  so the new sentences in `docs/area-contract.md` and `pattern/PATTERN-config-layers.md` describe the code as it stands.

## Merge danger

**Door:** two-way
**Blast radius:** docs
