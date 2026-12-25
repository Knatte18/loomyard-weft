# Let a beam's auto button go back to inheriting its parent's level

A click on `auto` in a beam now goes through off, on and inherit, in that order.
Before, it only switched between off and on,
so a clicked beam kept a value of its own until someone ran `lym config beam --unset autonomy`.
Inherit removes the beam's own `beam.autonomy` and copies nothing, so a later change above reaches the beam.
The prime has nothing to inherit from, and its button keeps off and on.

- An inherited level reads `[auto]`.
  The colour still tells which level is in force.
- The message after a click to inherit names the level in force and the worktree it comes from.
- `lym beam autonomy` says whether the level is the worktree's own or inherited, and from where,
  in the new `inherited` and `from` fields.
- A new beam starts at inherit: the `beam.autonomy` its `beam.yaml` forked with is removed along with the account keys.
  Beams that already exist keep whatever value their files hold.
- The orch role text and the `set-autonomy` row now leave unsetting the level, as well as setting it, to the operator.

## Design decisions

- Choosing off or on in a beam that inherits that same level now writes it as the beam's own,
  where before a level already in force wrote nothing.
- A click to inherit removes only a level in the beam's tracked `beam.yaml`.
  A level set by the local config file stays, and the bar says where to change it.
- The button's state line gains one word for "this is a beam" and one for "inherited",
  and each click names the value it asks for,
  so a second click made before the bar redraws does not move one step further.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
