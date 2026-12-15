# Card gate can name a package its own card deletes; weaver stops after long attempts

`card-gate-names-deleted-package` · Task · bug, loom, webster, gate · starting · Worktree-Create

Imported from [issue #468](https://github.com/Knatte18/loomyard/issues/468).

A card gate can name a package that its own card deletes, and nothing in plan validation catches it.

What happened: a run's last card (a card retiring a package) listed the package it deletes in its gate's tier0 package list.
The Weave row stopped twice in a row, in attempt 1 and again in attempt 2, with the same cause:

> batch 06-retire-board-server (cards 06-retire-board-server) stopped: the card gate names the deleted ./internal/boardserve as a tier0 package and fails with directory not found; drop that package from the card's gate package list, or run the plan-level verify, since no source change clears it

> batch 06-retire-board-server (cards 06-retire-board-server) stopped: Drop ./internal/boardserve from the verify gate's package list: the only failing identity is that package, which card 6 deletes, so no source change clears it

Both halts were `anomaly: escalation-to-human` at Weave.
The first stop came at 08:12 after a Weave row that began at 07:22, so roughly 50 minutes went into a gate that could never pass.
The run then re-entered Plan-Burler-Review twice before Weave could continue.

Why it is abnormal: no weaver attempt or fixer can clear a gate that points at a directory the card removes.
The plan bouncer and plan reviewer passed a plan whose gate was unsatisfiable, and the weaver spent its attempts before escalating.

What to do: have plan validation (or the card gate itself) drop or skip gate packages whose directory the card deletes, or reject such a plan at Plan-Bouncer.
The weaver could also classify "directory not found" for a package the card deletes as a gate-list defect up front, not after attempts.

Provenance: hub-view-board-cost/loom-halt.md, hub-view-board-cost/loom-halt-2.md
