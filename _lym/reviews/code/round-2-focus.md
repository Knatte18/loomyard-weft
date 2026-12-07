---
round: 2
focus:
  - "internal/dobbyengine/piecer.go startPiecer and its wiring in internal/beamcli/dobbydeps.go: is the piecer's nudge wait taken from the keep-warm resolver for the piecer's role on the engine the piecer launches on, and what wait results when that engine's cap is zero or the resolver fails?"
  - "internal/dobbyengine/piecer.go startPiecer: for every value of beam.piecer_timeout_min and every engine, does the `--timeout` handed to `lym creel post --wait-reply` stay under the one-hour foreground ceiling of the piecer's shell tool?"
  - "docs/overview.md piecer paragraph, internal/dobbyengine/doc.go, the beam.piecer_timeout_min comment in internal/dobbyengine/template.yaml, contracts/stencils/beam/beam-template-piecer.md and _lym/landing/summary.md: does each describe the wait the code now computes, and does the stencil tell the piecer how to run `nudge` only when it holds that verb?"
---
