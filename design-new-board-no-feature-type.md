# Ship all four board types, bug, enhancement, feature and research, with a new hub

`new-board-no-feature-type` · Task · enhancement, board · running · Friction-Reflect

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

The first `lym board upsert` on the new hub carried the label `feature` and was refused:
the board template lym ships (`internal/boardengine/template.yaml`) holds the types `bug` and `enhancement` only.

## Decision (operator, 2026-12-11)

Every new hub's board ships with all four types: `bug`, `enhancement`, `feature` and `research`.

- `bug`: something is broken or behaves wrongly.
- `enhancement`: something the tool already does gets cheaper, clearer or sturdier, with no new capability.
- `feature`: the tool gains something it cannot do today.
- `research`: a measurement, bench or study.

The descriptions name no hub, since every new hub gets them.
`enhancement` narrows from the template's present "a new capability or an improvement", since `feature` now holds new capabilities.
