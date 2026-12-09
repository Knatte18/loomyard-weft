# Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt

`tenter-config-dir-in-bolt` · Note · enhancement, shuttle, config

## What was seen

lym builds tenter's area ruleset at each start from the hub's geometry plus `area-<hub key>.grants.yaml` in the user's lym config dir (`internal/areaengine/doc.go`).
The grants file is machine-local, so a hub's confinement does not follow it to another machine.

## The idea (operator, 2026-12-09)

- tenter reads its config from the directory `TENTER_CONFIG_DIR` names, set per tenter instance.
  lym's config module stays lym's own; tenter never loads it.
- lym sets `TENTER_CONFIG_DIR` at every tenter start it makes.
  By default it points at one `_tenter/` directory in the hub's Bolt checkout, shared by every worktree of the hub and tracked in Bolt's git.
- A worktree that needs its own config gets a directory of its own, and lym points `TENTER_CONFIG_DIR` there instead.
- What is machine-specific, such as worktree, Bolt and git common dir paths, lym still computes at each start.
  What is the same for the hub moves from the local grants file into `_tenter/`.
- Agents see `_tenter/` read-only, so no agent widens its own confinement.

tenter's side, the variable and the config it reads from that directory, belongs to the tenter hub.
