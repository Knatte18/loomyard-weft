# Burler fixer: guard instruction follows the scoper, and an unbuildable design finding goes to the parent

`guards-refused-scoper-none` · Task · bug, gate, burler, shed · draft

Depends on: [`lymnet-module-base`](design-lymnet-module-base.md), [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md), [`step-loops-sigterm-unrecorded`](design-step-loops-sigterm-unrecorded.md), [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md)

Two fixes in the burler fix half (`internal/burlerengine`).

## The guard instruction under a scoper that refuses it

Imported from [issue #482](https://github.com/Knatte18/loomyard/issues/482).

The `source` fix-scope rules (`fixScopeRules` in `internal/burlerengine/prompt.go`) tell every fixer
that green is a passing `lym gate test --guards` call.
`lym gate test` refuses `--guards` under any `gate.scoper` but `go`.
The rules add "Under a scoper that refuses `--guards`, run the call without it",
yet a fixer on a hub with scoper `none` still hit the refusal and reported it.

Render the rules by the hub's scoper, so a fixer under a scoper that refuses `--guards` is told a call without it.

## A design finding no fix round can build

Imported from [issue #483](https://github.com/Knatte18/loomyard/issues/483).

A fixer that gets a `design` finding it cannot resolve, such as one whose premise does not hold for this codebase
or whose fix is a redesign, has only `disputed` (on its two grounds) or `deferred`.
Only `decision`-class findings are routed to the run's parent for a ruling.
A carried finding deferred in two rounds in a row already escalates (`redeferredCarriedDetail`
in `internal/shedadapters/bouncerstalemate.go`),
but a finding deferred once can close with no ruling.

Give the fixer a way to hand such a finding and its reason to the run's parent, and record the parent's ruling.
Build it on the existing routing of `decision`-class findings and its rulings.

Evidence, quoted from the fixer's friction note:

> F1 asked for a port of a reference's hoisting limit as if it were a change at the string top, but the reference's limit lives in two extra cells of its banded solve and a PID-driven motor, which Models' chain has none of; no fix round can build that, and the finding class `design` gave no way to hand it to the parent but deferral.
