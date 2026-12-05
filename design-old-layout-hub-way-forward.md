# An old-layout hub gets a wrong way forward, and clone --reset refuses rewritten tags

`old-layout-hub-way-forward` · Task · bug, config, fabric · running · Code-Burler-Review

## Seen (orch, 2026-12-05)

The quarry hub on Neve was cloned on 2026-10-27, with the old layout: `_board` beside the pairs, no `_bolt`.
Under today's lym, `lym s` in its prime failed with `config file .../_lym/config/fabric.yaml not found; run "lym config reconcile"`.
`lym config reconcile` reported success and wrote nothing that helped, so `lym s` failed the same way again.
`missingBaseError` in `internal/configengine/config.go` names `lym config reconcile` whenever no board directory is found, which is the case for a hub with the old layout.
The way out was `lym fabric clone --reset`.
It refused on 38 local `archive/*` tags whose commits origin lacks, though origin holds the same tags with the same trees after a history rewrite.
The hub was then moved aside and cloned afresh.
The fresh clone kept the weft's October `profiles.yaml`, whose `light`, `budget` and `docs` profiles had the old flat shape.
`lym s` then warned that the default run profiles did not read; the orch rewrote them to the template's shape with `lym config profiles`.

## Idea

- When no board directory is found, tell an old-layout hub (a `_board` directory, no `_bolt`) apart from other cases.
  Name its way forward: `lym fabric clone --reset <weft-url>`, or moving the hub aside and cloning again.
- Have the hub reconcile carry an old-shape profile in `profiles.yaml` over to the per-recipe shape, or flag it with its fix, as it does for other reinterpreted values.
- In the dirtiness check of `lym fabric clone --reset`, count a local tag as pushed when origin holds a tag of the same name and the same tree.
