# P0 holds the hub value of beam settings, no separate hub default

`p0-is-the-hub-beam-value` · Task · enhancement, config, reconcile, board · running · Code-Burler-Review

## Seen

The per-task beam keys (`autonomy`, `pull_request`, `land_notice`, `run_watch`, `window_placement`) resolve from the task's own worktree, then each worktree above it up to the prime (P0), then the hub default `_bolt/_lym/config/beam.yaml` (written with `--layer default` from the prime), then the template.
P0 is always the top beam, so the hub default only decides when P0 leaves a key unset, and it gives the operator two places that both look hub-wide.
The Bolt README's Settings table marks a P0 value "(hub-wide)".

## Operator decision (2026-11-30)

P0 is the hub value; there is no separate hub-wide beam value.

## Idea

- The beam keys' chain ends at P0, then the template; the hub default `beam.yaml` in Bolt no longer takes part for them.
- Reconcile moves any value the hub default holds into P0's `beam.yaml` once, where P0 leaves that key unset, and drops the hub default file or those keys from it.
- `lym config beam --layer default` refuses for these keys and names P0's worktree layer instead.
- The README's Settings table and docs drop "hub-wide" for beam keys; P0's row is the hub's value.
- Weigh `beam.max_runs`, whose stack also reads the hub default, in the same way.
- `beam.hub_max_runs` stays as it is: only the prime's config stack (hub, machine and prime layers) decides it, and this task does not change how it resolves.
