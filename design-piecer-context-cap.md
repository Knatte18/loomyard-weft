# Cap the piecer session's context at its launch

`piecer-context-cap` · Note · enhancement, dobby, shuttle

## Seen (2026-12-05, full-piecer Code-Review F8)

The piecer runs on the haiku alias, and the orch rules keep Haiku workers under 100k context.
No model-spec parameter or config bounds the piecer's context: `internal/modelspec` resolves haiku with no context parameter, and only the stencil's advice to read a few files bounds it.

## Idea

Give a launch a context cap that the piecer sets below 100k, so the bound holds without the stencil.