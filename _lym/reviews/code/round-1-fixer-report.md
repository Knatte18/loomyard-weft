---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, commit `aeae9e0c4`: `internal/gatecli/doc.go:243` now reads "Every such refusal but the `tier0` one closes with a clause for a session that is not the prime:".
- F2, commit `e20a82e11`: `preflightGate` in `internal/loomcli/preflightgate.go` takes `location *lymcwd.Location` and calls `fabricengine.ConfigDirs(location)` inside the closure before `gateslot.LoadConfig`; its doc comment says it reads the config dirs at each call; imports swapped from `configengine` to `fabricengine` and `lymcwd`. `internal/loomcli/wiring.go` passes `preflightGate(location)`, keeping the file at its line cap.
- F3: `_lym/landing/summary.md`, Design decisions, the reason of the "check runs for every loom recipe" bullet now names agent rows or a gate row whose `Config.Gate` lookup meets the same refusal. The file sits under `_lym`, so it is not committed. `lym loom validate-description` returned ok.

No test was added or changed, so no red-check applies.
`go vet ./internal/loomcli` and `go vet ./internal/gatecli` pass, and `lym loom lint-comments` reports ok.
The round ran no `lym gate test`, since no test changed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
