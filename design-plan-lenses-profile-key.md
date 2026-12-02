# A run profile can set the plan writer lens fan, or turn it off

`plan-lenses-profile-key` · Task · enhancement, loom, profiles, weaver, config · running · Code-Burler-Review

## Seen (2026-12-02)

`tapestry.plan.lenses` is category guard in `TapestryConfigSpec` (`internal/loomengine/tapestry.go`) since 548291383 (2026-11-26).
A run profile reaches a run through the pair's local layer, where batten's Seed-Child writes it,
so no profile can turn the plan writer's forks off or name another fan.
Adding `"lenses": ""` to a profile was refused by the loader:
"key tapestry.plan.lenses is guard and cannot be set in a local override".
Before that commit the operator benched plans with and without the forks by switching them per run.

The key switches the whole twill review of Plan-Write:
set, the lead explores, fork0 writes the plan and one fork per lens reviews it;
empty, the lead writes the plan alone with no forks.

## Change

Open `tapestry.plan.lenses` to the local layer, as `loom.code.reviewer_fan` is (`internal/loomengine/config.go`):
its value names only a fan the guarded `lenses.yaml` defines, or `""` for no forks.
Update the comments in `tapestry.go` and `config.go` that say no local override can turn the lens forks off.
`loom.discussion.lenses` stays guard.

## Operator decisions (2026-12-02)

- Profile `lean`, already in the hub's `profiles.yaml`, keeps the plan writer's forks:
  with no Plan-Review round, the lens forks are the plan's only review.
- The key is opened for benching and for other profiles, never to change `lean`.
