# Keep a dev build from rewriting hubs that are not its sandbox

A dev build treated any hub it was started in as its own:
it reconciled the hub-wide config, wrote reinterpretation markers, seeded stencils and specs, and committed them.
The installed `lym` could then refuse a value the dev build had written.
Outside its sandboxes, a dev build now writes no tracked hub-wide file on its own or from its own templates,
apart from the first config of a new hub.
An explicit edit, such as `lym config <module> --set` or a `lym heddle` write, is still saved.

## Behaviour

A dev build's sandboxes are:

- the hubs that `creel.sandbox_hubs` lists in the hub of the worktree it was built in, each recorded on this machine;
- the throwaway hubs under that worktree's harden sandbox root.

The hub it was built in is never one, also when it lists itself.
A list that does not read lists no hub.

In any other hub, a dev build:

- refuses, before writing or starting anything, `lym beam start`, `lym beam start-goal`, `lym machine start`
  and `lym adopt`, the hidden `adopt check` included, while `adopt --archives` still runs;
- refuses `lym stencil sync`, `lym config preset` and an applied `lym config reconcile`;
- skips the config reconcile, the stencil and spec seeding, the `lym fabric reconcile` hub-wide heal
  and the rendering of `HEDDLE.md` and the files it indexes, while a `lym heddle` write still saves its change;
- stops with an error where a command needs autonomy cells that the skipped reconcile would have renamed.

`lym machine start` without a shortname refuses before the first hub if any hub it would start is not a sandbox.
A dev build's `lym fabric clone` writes the first config, the reinterpretation markers and the per-worktree repo defaults
of a new hub whose board holds no config, sandbox or not:
such a hub has no settings to rewrite, no verb runs in it without its first config,
and no later seeding by that build would add the defaults.
A clone that joins a hub whose board holds config writes none outside a sandbox.
The production build and a build with no channel behave as before.
Desktop launchers are not part of this change.

## Design

- `sandboxhub.RefuseDevBuild` and `sandboxhub.DevBuildLeaves` hold the decision.
  The second answers a yes or no and warns once per hub and process;
  the first returns the refusal, which a verb fails with or, in the `lym fabric reconcile` heal,
  reports under `hub_config_detail`.
- `./deploy-dev` stamps the worktree's path into the new `buildinfo.Checkout`.
  A dev build without that stamp has no sandbox.
- `pattern/PATTERN-config-layers.md` now requires any code that writes tracked config, stencils or specs
  from the binary's own templates to ask `sandboxhub` first.

## To check by hand

- Whether a dev build's clone should write a new hub's first config at all (`internal/fabriccli/clone.go`).
- That a new hub cloned outside the sandboxes gets every per-worktree repo default
  (`writeCloneHubConfig` in `internal/fabriccli/clone.go`).
- That no config preset or applied reconcile path is left ungated
  (`internal/configcli/preset.go`, `internal/configcli/reconcile.go`).
- That no path renders a `HEDDLE.md` page outside the sandboxes
  (`internal/heddlecli/verbs.go`, `internal/heddleengine/replayer.go`, `cmd/lym/main.go`).

## Merge danger

**Door:** two-way
**Blast radius:** hubs
