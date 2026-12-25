# Give the auto button of a beam a third value, inherit

`auto-button-inherit` · Task · enhancement, reed, workspaces · draft

## Operator decision (2026-12-25)

This task waits until the operator has planned the project further; release it only on their word.

## Operator decision (2026-12-25)

The `auto` button stands on the bar of every orch, and in a beam it has three values: off, on and inherit.
Inherit means the value of the parent, up to the prime, whose value is the hub's default.

## What was seen

- The button is drawn in the prime's and in every beam's session, and a click writes `beam.autonomy` in that worktree's own config.
- A beam that sets no `beam.autonomy` already follows the nearest beam above it that sets one, and else the prime.
- A click only switches between off and on.
  Once clicked, the beam holds a value of its own, and only `lym config beam --unset autonomy` takes it back to the parent's.
- The button does not show whether the value is the beam's own or its parent's.

## What to change

- A click in a beam goes through off, on and inherit, in that order.
  Inherit removes the beam's own value, so later changes above reach the beam; it never copies the parent's value.
- An inherited level looks as the same level does today, off or on, in a lighter colour (operator, 2026-12-25).
  So the button always shows which level is in force, and the colour tells whether it is the beam's own.
  Inherited off must be as easy to tell from off as inherited on is from on, on a dark and a light terminal.
- The message after a click to inherit names the level in force and the worktree it comes from.
- The prime has no parent, so its button keeps off and on.
- `lym beam autonomy` says whether the level is the worktree's own or inherited, and from where.
- A new beam starts at inherit.
  Check this for a beam made under another beam: its `beam.yaml` may be forked from the parent's records with the parent's value in it,
  which would hold that value after the parent changes.
- Only the operator sets the level, as today.

The switch in the hub view shows the prime's level alone and stays as it is.
