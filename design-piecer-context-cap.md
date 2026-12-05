# Cap the piecer session's context at its launch

`piecer-context-cap` · Task · enhancement, dobby, shuttle · running · Code-Burler-Review

## Seen (2026-12-05, full-piecer Code-Review F8)

The piecer runs on the haiku alias, and the orch rules keep Haiku workers under 100k context.
No model-spec parameter or config bounds the piecer's context: `internal/modelspec` resolves haiku with no context parameter.
The arbiter of `full-piecer` kept the haiku default as built:
the stencil's reading limit, the cold one-stop prompt and `beam.piecer_timeout_min` stand for the under-100k bound.

## Idea

Give a cold agent's launch a hard context cap, which the piecer sets below 100k, so the bound holds without the stencil.
