# Change an approved peer's slot cap with lym peer slots

`peer-slots-verb` · Task · enhancement, farm, cli · running · Code-Burler-Review

## Problem

Raising the slot cap of a peer that is already approved, such as Neve on Septim, needs a whole new `lym peer approve`.
That approval shows a pairing code and asks for a yes at a terminal.
It refuses with no terminal, so it cannot run over the operator's Septim admin link, which the operator opens for this kind of step.

## Change

- Add `lym peer slots <name> <count>`: it changes the slot cap of a peer this machine already approved, keeping its hubs and its link.
- It asks for the operator's yes at a terminal, showing the old and the new cap and the pool and thread count.
- `--yes` answers that question, and is taken only outside every strand and tent, so the orch can run it over the admin link, where the shell is the operator's own login.
- Under a strand or in a tent it refuses as `lym peer approve` does, `--yes` or not.
- `lym peer approve`'s no-terminal refusal names `lym peer slots` when the peer is already approved and only the cap differs.
- Document the verb with the peer verbs.
