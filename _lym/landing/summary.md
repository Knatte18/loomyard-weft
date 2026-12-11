# Ship the feature and research board types with every new hub

The board template in `internal/boardengine/template.yaml` held only the types `bug` and `enhancement`,
so a new hub's board refused its first entry labelled `feature`.
The template now ships four types:

- `bug`: something is broken or behaves wrongly.
- `enhancement`: something the tool already does gets cheaper, clearer or sturdier, with no new capability.
- `feature`: the tool gains something it cannot do today.
- `research`: a measurement, bench or study.

## Design decisions

- `enhancement` narrows from "a new capability or an improvement to an existing one",
  since `feature` now holds new capabilities.
- The descriptions name no hub, since every new hub gets them.
- No config reinterpretation ships.
  `types` is an open map whose entries are the repository's own, so an existing hub's board file keeps the types it already holds;
  only a board seeded from the template after this change gets the four.

## Tests

`TestConfigTemplate_ResolvesToDefaults` and `TestLoadConfig_ScalarKeysAndTemplateDefaults` pin the template's resolved types and their order.

## Merge danger

**Door:** two-way
**Blast radius:** board
