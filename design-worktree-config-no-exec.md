# Worktree config layer refuses executable keys and shuttle.tenting

`worktree-config-no-exec` · Task · bug, config, reed, shuttle · starting · Worktree-Create

Depends on: [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md)

## Why

The study `docs/research/llm-code-run-unconfined.md` (paths 10 and 11):
the worktree's tracked config layer `_lym/config/<module>.yaml` gets no category check.
An agent can set there what lym runs outside every tent,
and can turn tenting off for its own worktree, which lands with the task.

## What to build

- The worktree layer refuses `CategoryExecutable` and `CategorySourcedFile` keys, as the local layer does,
  both on load and in `lym config --layer worktree --set`.
  This covers `reed.tmux`, `reed.shell`, `reed.tmux_conf` and `reed.buttons`.
- `shuttle.tenting` is settable only in the hub's default layer in Bolt and the template;
  a worktree, machine or local layer that sets it is refused.
