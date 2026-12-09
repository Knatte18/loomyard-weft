# Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt

`tenter-config-dir-in-bolt` · Note · enhancement, shuttle, config

## What was seen

lym builds tenter's area ruleset at each start from the hub's geometry plus `area-<hub key>.grants.yaml` in the user's lym config dir (`internal/areaengine/doc.go`).
The grants file is machine-local, so a hub's confinement does not follow it to another machine.

## The layout (operator, 2026-12-09)

tenter's side, owned by the tenter hub:

- tenter reads its config from the directory `TENTER_CONFIG_DIR` names.
- Without the variable, tenter takes `_tenter/` at the git root of the directory it is started from,
  or in that directory itself outside a repository.
  A plain repository thus carries its own `_tenter/`, committed with its code.
- tenter mounts the config directory read-only inside the confinement.
  Inside a repository that means git cannot change `_tenter/` from within tenter, as a checkout to a branch with another `_tenter/` would;
  config is edited outside tenter, and tenter's approval of a changed policy catches config that arrives by a pull.
- One directory applies; tenter never merges several.

lym's side, this note:

- lym sets `TENTER_CONFIG_DIR` at every tenter start it makes, to one `_tenter/` directory in the hub's Bolt checkout.
  It lies outside every worktree, so no git work in a task worktree touches it;
  every session of the hub shares it, and it follows the hub to other machines through Bolt's git.
- Because lym always sets the variable, a session started at an anchor below the worktree root gets the same config,
  and a `_tenter/` in the code repository is ignored under lym.
- A worktree that needs its own config gets a directory of its own, and lym points `TENTER_CONFIG_DIR` there instead.
- What is machine-specific, such as worktree, Bolt and git common dir paths, lym passes at each start, never through the directory.
  What is the same for the hub moves from the local grants file into `_tenter/`.
- lym's config module stays lym's own; tenter never loads it.
