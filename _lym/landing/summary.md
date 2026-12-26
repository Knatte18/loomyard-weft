# Keep a dev build from rewriting a hub that is not its sandbox

A dev build started in the wrong hub used to take that hub for its own.
It reconciled the hub-wide config, wrote reinterpretation markers, seeded stencils and specs, and committed it all.
The installed lym could then refuse a value the dev build had written.

A dev build now writes the tracked hub-wide files of its sandboxes alone.
Its sandboxes are the hubs that `creel.sandbox_hubs` of the hub it was built in lists.
The hub it was built in is never one, even when it lists itself, and a list that does not read counts as empty.

In every other hub:

- `lym beam start`, `lym beam start-goal`, `lym machine start` and `lym adopt` refuse before they write or start anything.
  The message names the installed lym and, for a trial, `creel.sandbox_hubs`.
  `lym machine start` checks every hub it would start before it touches the first.
- Every other verb goes on with the config as it stands and warns once per process that nothing was reconciled.
- `lym fabric reconcile` still repairs pairs, and says under `hub_config_detail` why it left the hub-wide config.
- `lym stencil sync` and `lym config reconcile --layer default --apply` refuse,
  since all they would write is the dev build's own content.

The installed build and a build with no channel behave as before.

## Design decisions

- `internal/sandboxhub` holds the one decision, as `RefuseDevBuild` and `DevBuildLeaves`.
  `hubreconcile.Ensure`, the seeding, the start verbs, the clone and the other writers all ask it.
- `./deploy-dev` stamps the build with its checkout, in the new `buildinfo.Checkout`, which leads to the hub whose list counts.
  A dev build made before this change behaves as it did.
  One built with the dev channel by another route carries no checkout, so it has no sandbox.
- A listed shortname counts only when the machine record of hubs holds it at that path, as for a run session's writes,
  so a second clone of a sandbox is refused.
- The throwaway hubs `lym harden sandbox new` makes under the build's own worktree count as its sandboxes.
  They exist to run on that worktree's dev build and stand in no list.
- `lym fabric clone` from a dev build still writes the first config of a new hub, which holds no settings yet.
  When it joins an existing hub, it leaves the config alone.
- `lym adopt --archives` only reads, so it is not refused.
- Writes whose content the operator gives, such as `lym config <module> --set` and board writes, are unchanged.

## To check by hand

- Run a build from `./deploy-dev` in a hub that `creel.sandbox_hubs` lists, and see that it starts and reconciles as before.
  In the hub it was built in, `lym beam start` refused and `lym stencil list` warned once.
- The refusal of `lym stencil sync` has no test of its own.

## Merge danger

**Door:** two-way
**Blast radius:** hubreconcile
