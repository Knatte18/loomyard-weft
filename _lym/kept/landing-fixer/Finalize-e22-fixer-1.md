verdict: fixed

## Parent changes

## Fixes

- 8d187f3a3 — `FlagProfileTriageBatchCap` decoded profiles.yaml as nested profile/recipe/module/key maps, so the `defaults` entry (recipe → profile name) failed the decode and broke both `TestDecideHubBaseFile_ProfilesStillLoadAfterARecipesBlocksDrop` pawl cases; it now walks the YAML nodes and passes over entries holding no blocks, and `TestFlagProfileTriageBatchCap` gained a `defaults` entry in its input. Tier 2 of `./internal/configsync` and `./internal/dobbyengine` passes.
