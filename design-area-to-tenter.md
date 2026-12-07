# Take the area kernel out of lym and call tenter

`area-to-tenter` · Note · enhancement, reed

## What was decided (operator, 2026-12-07)

The confinement kernel of lym's closed area (Landlock, seccomp, the ruleset, the contract) moves out of lym
into its own Go module, tenter (`Knatte18/tenter`), built and tested apart from lym.
tenter rewrites lym's own Landlock code in its own repository, reading a frozen clone of loomyard
at `9a1d2a46c7a8` (the landing of `area-shell-bashrc`), and never changes this repository:
loomyard itself removes the moved code from lym and makes lym a caller of tenter.

## Idea

Once tenter's first version is released and tested, one task on this board:

- adds tenter as a dependency of lym, at a pinned version;
- replaces the generic kernel parts of `internal/areaengine` with calls into tenter,
  handing it lym's area grant list;
- removes the code tenter now owns from `internal/areaengine` and `internal/areacli`;
- keeps in lym what tenter's design leaves here: hub geometry turned into grants, the supervisor and its scopes,
  the inside test creel uses, `lym area deploy`, reed's view of the area, the narrowed session rulesets,
  and Claude's per-hub state home.

The split between the two sides is the one in tenter's decision record for `tenter-first-version`;
ask ten:orch for it when this note becomes a task.
It waits on tenter, which is outside this hub: ten:orch posts ly:orch when tenter's version is ready.
