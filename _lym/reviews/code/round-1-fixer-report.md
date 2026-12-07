---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed shuttleengines.KeepWarm reads the caps of the shuttle.engine engine, while the piecer launches on the engine beam.piecer's model picks; the cap now comes from a new KeepWarmOn that takes that engine."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1 (a0b12fbb0, 93c2d3f15): the nudge wait is capped at the piecer's keep-warm cap, through the new `PiecerDeps.KeepWarmCap` seam wired in `internal/beamcli/dobbyagents.go`; a zero cap leaves the wait alone.
  - Fixed differently: the proposed `shuttleengines.KeepWarm` was not used for the piecer. `keepWarmWith` looked up `cfg.Engine`, so a Claude piecer on a hub whose `shuttle.engine` is Codex would have got a zero cap. `shuttleengines.KeepWarmOn` resolves the caps of a named engine.
  - The facts the review left unverified: `internal/dobbyengine/seam_enforcement_test.go` allows no `shuttleengines` import, so the seam stays; the strand name carries the hub shortname and the piecer role, with no slug.
- F2 (a0b12fbb0): the wait is also capped at `piecerNudgeWaitCeiling`, 55 minutes.
- F3 (d53e5e75c): the stencil's foreground line applies only when `nudge` is among the piecer's verbs.
- F4 (a0b12fbb0): `TestPiecer_RunNotice` dropped the static-prose assertion; the commit carries the `Loosened-Check` line. The remaining assertion ran in the gate. A broken include fails the prompt fill, which the row's started count catches, as the review expected; this was not broken on purpose.
- F5 (42a4b92ec): `docs/overview.md` and the `beam.piecer_timeout_min` comment say how long the nudge waits.
- `_lym/landing/summary.md` updated to match, and `lym loom validate-description` passes.

Red checks:

- `TestPiecer_RunNotice`: with the keep-warm `min` removed from `startPiecer`, the rows that start a piecer failed on the `--timeout 4m0s` assertion.
- `TestKeepWarm/a_named_engine_wins_over_the_configured_one`: with the configured engine taking precedence over the named one, it failed with `Cap:0s`.

Gate: `lym gate test ./internal/shuttleengines ./internal/dobbyengine ./internal/beamcli` passed at tier 0 before the last commit, which followed it with comment-only edits and a `go vet`. The shuttleparity, stencilstore and contracts packages passed after the stencil change.

## Self-check

- fix-code-correctness, LOW, cap follows `shuttle.engine`: fixed (93c2d3f15).
- fix-consistency, MEDIUM, change description stale: fixed.
- fix-consistency, MEDIUM, "piecer's keep-warm cap" not held across engines: fixed (93c2d3f15), the same defect as above.
- fix-consistency, LOW, `PiecerDeps` nil contract omits `KeepWarmCap`: fixed (93c2d3f15).
- fix-proposal, MEDIUM, F1 cap follows `shuttle.engine`: fixed (93c2d3f15).
- fix-affected-set, LOW, `PiecerDeps` nil contract omits `KeepWarmCap`: fixed (93c2d3f15).

## Disputed

## Deferred

## Rulings
