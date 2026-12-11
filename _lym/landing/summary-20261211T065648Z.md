# Refuse executable keys and shuttle.tenting in a worktree's config file

A hub worktree's tracked `_lym/config/<module>.yaml` lands with its task and is inherited by every worktree forked after it.
Its loads and writes ran no category check, so a session could set `reed.tmux`, `reed.shell`, `reed.tmux_conf` or `reed.buttons` there.
Reed runs those keys outside every tent.
A session could also turn `shuttle.tenting` off, or on, for its own worktree.
This closes paths 10 and 11 of `docs/research/llm-code-run-unconfined.md`.

## What changes

- `configengine.ValidateWorktree` refuses a key classified executable, sourced-file or confinement in a hub worktree file.
  It runs when a load reads the file, through `readLayers`, and when `Set` or `Edit` writes it,
  which covers `lym config <module> --layer worktree --set` and the editor save.
  The refusal is marked `ErrInvalid`. It names the full key, the `--layer worktree --unset` that removes it,
  and the `--layer default --set` that sets it from the prime instead.
- A standalone worktree's file is its base layer and takes no check.
- A retired key in a worktree file is still only warned as unknown, since no loader reads it.
- A new category, `CategoryConfinement`, marks a key that decides whether lym confines what it starts.
  It is closed to the local and machine layers like every other category but none, and to the worktree layer by the new check.
  Only the hub's default layer sets it.
- `shuttle.tenting` moves from `CategoryNone` to `CategoryConfinement`.
  A local refusal of a confinement key, which covers a task's `run_settings` too, ends with the default-layer set as its way forward.
- `Edit` now validates every layer above the base, so a hub worktree save goes through the same check and restore path as a local save.

## Design decisions

- Only executable, sourced-file and confinement keys are closed to the worktree file.
  Guard and cross-pair keys stay open there, since the requirement names only those that run code or decide confinement.
- `shuttle.tenting` got its own category rather than `CategoryGuard`.
  Guard keys stay legal in a worktree file, and the switch has to be closed there.
- The live hub's worktree and local files hold none of the newly refused keys, so no reconcile step or reinterpretation ships.
- `gatecli` and `claudecli` still run outside tenter, with a warning, when the shuttle config fails to load.
  A refused worktree file can therefore still leave a gate call run by an unconfined driver outside tenter.
  That is filed separately rather than widened into this change.

## Docs

`PATTERN-config-layers` gains the Confinement category and the worktree rule.
The `configengine` and `configcli` package docs, the shuttle template comment, `docs/overview.md` and the study's preamble and index entry follow.

## Tests

- `TestLoad_LayerStack` gains a refused hub worktree file holding an executable key, and a retired executable key that only warns.
- `TestValidateLocal` gains worktree-rule rows for each closed category and for open keys, plus a local refusal of a confinement key.
- `TestSet` gains refused hub worktree writes of an executable and a sourced-file key, and a standalone base that takes one.
- `TestEdit` gains a refused hub worktree save that restores the previous bytes.
- `TestLoadConfig_TentingOnlyFromTheHubDefault` pins that the default layer turns `shuttle.tenting` on.
  It also pins that a worktree or local file setting it fails the load.
- `TestRunner_TentingChanged` now flips the switch in the default layer, since a local file can no longer hold it.

## Merge danger

**Door:** two-way
**Blast radius:** config
