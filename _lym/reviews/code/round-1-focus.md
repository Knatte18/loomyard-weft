---
round: 1
focus:
  - "Upgrade of an existing hub: follow webster.yaml and weaver.yaml files that lack batch_profile, and a batcher.yaml that still sets active, through the config load, the hub reconcile, the Preflight row and the CLI wiring. What profile does each implementer get, and can any path refuse or regroup before or after the one-time rewrite?"
  - "batcher.RetireActive and the retired-key refusal (internal/batcher/reinterpret.go, config.go): does each layer that can set active (hub base, repo default, local, run settings, standalone state dir) end at a refusal or rewrite whose way forward works as written, including the `lym config <module> --layer default --set` command in the report line and non-scalar or empty values?"
  - "Resolution sites of the profile name: does every place that builds or checks a batchifier for either implementer (loomcli wiring and preflight closure, loomshed producers, webstercli hub and standalone wiring, any weaver verb, configreg CheckLoad) use that implementer's own key, and do the Stuck reasons and error labels point at the file that holds the fault? Check also that a recipe or run using one implementer is not blocked by the other's config."
  - "Weaver's new ladder (internal/weaverengine/template.yaml): does haiku[medium] resolve and launch through the shipped model registry and engine, and does any code, test, doc or comment depend on the former rungs or their order?"
  - "Leftover statements of the old design: search code, specs, stencils, docs, template comments and sandbox or benchmark setup for batcher.active, batcher.Active, an 'active profile' or an 'active batchifier', and check that the docs the repository requires for a config change landed in the diff."
  - "Check the change description against the diff, in particular its Merge danger door and blast radius against everything the diff can break, and its Tests section against the tests added."
---
Seed focus from the decision record's board entry, the change description and the non-test diff.
The test diffs have not been read.
