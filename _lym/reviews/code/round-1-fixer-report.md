---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit 6bb425c37: `docs/dotnet-hub.md` Inert paths section no longer says Finalize's gate takes no carry.
  It now says the gate takes such a carry only from a pass a run made on the ancestor's tree, never from an entry an earlier carry wrote,
  and on its own tree reuses only a pass of that tree or of a tree the format step alone turned into it.
- F2, commit 809fa2a1a: `internal/gatecore/green.go` `GreenOpening.ExactTreeOnly` and `OpenGreen` docs now describe the same rule,
  matching the `greenRun.exactTreeOnly` comment in `internal/gatecli/green.go`.
- `go build ./internal/gatecore` passes and `lym loom lint-comments` reports ok.
- No test added or changed, so no red-check.

F3 is a `decision`-class finding held by the parent and is left out of this report.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
