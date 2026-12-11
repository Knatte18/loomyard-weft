# Refuse executable keys and shuttle.tenting in worktree config files

A hub worktree's tracked config file, `_lym/config/<module>.yaml`, had no category check.
An agent could set there what lym runs outside tenter, or turn tenting off for its own worktree,
and the file lands with the task and reaches every worktree forked after it.
This makes proposed changes 10 and 11 of `docs/research/llm-code-run-unconfined.md`,
with the limit named under "To check".

What changes in a hub:

- A worktree's tracked config file refuses executable and sourced-file keys,
  such as `reed.tmux`, `reed.shell`, `reed.tmux_conf` and `reed.buttons`.
- `shuttle.tenting` is set only in the hub's default layer.
  A worktree, machine or local file that sets it is refused.
- The refusal applies when the file is loaded, and when `lym config` sets a key in it or saves an editor session.

**Existing files can now fail to load.**
A worktree or local file that already holds one of these keys is refused, including a local `tenting: true`,
which was a documented way to turn tenting on for one worktree.
Remove the key, and set it in the hub's default layer if it is still wanted.

A standalone worktree changes in one way: its local file now refuses `shuttle.tenting` too.
Set it in the tracked file, which is the base layer there.

## Design decisions

- `shuttle.tenting` gets a new category, `CategoryConfinement`, which closes a key to every layer above the hub default.
- The worktree rule is `configengine.ValidateWorktree`.
  It refuses only the executable, sourced-file and confinement categories, so guard keys such as `shuttle.deny_python`
  stay settable in the worktree file.
- A retired key is not refused by this rule, since no loader reads it.
  A key the template lacks is refused when a closed category covers it, such as an added button under `reed.buttons.task`.
- A standalone worktree's tracked file is its base layer and takes no worktree check.

## To check

- **A refused `shuttle.yaml` still runs unconfined in two places.**
  `gateConfinement` (`internal/gatecli/tenting.go`) and `operatorLaunchInTenter` (`internal/claudecli/machine.go`)
  warn and continue outside tenter on any shuttle config load error.
  So `tenting: false` in a worktree file still leaves that worktree's `lym gate test` and `lym gate red-first` commands,
  and its `lym claude` operator session, unconfined, now with a warning.
  The study and its index entry nevertheless record change 11 as made.
  Making both refuse on an invalid config is not part of this change.

## Merge danger

**Door:** two-way
**Blast radius:** config
