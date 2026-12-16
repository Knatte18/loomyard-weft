# Run agents on the git shim without the rest of tenting

`tenting-shim-only` · Task · enhancement, shuttle, git · draft

Depends on: [`area-trial-sandboxes-round-3`](design-area-trial-sandboxes-round-3.md), [`gitshim-faster-commit`](design-gitshim-faster-commit.md)

## Seen

The git shim sits on an agent's PATH only while `shuttle.tenting` is on, so its git rules cannot be tried apart from tenter's file and network confinement.
Most of what can stall a run in daily use under tenting is git: refused `push`, `rebase`, `stash` and `--amend`, and commits through the broker.

## Idea

Give `shuttle.tenting` a third state, `shim`, that puts the git shim on the agent's PATH and sends git writes through the broker,
with no tenter confinement.
A hub can then run its agents on the shim's git rules first and turn the full tent on later.
The shim stays a convenience and never the boundary: without the tent, an agent that calls the real git by its path skips it.
