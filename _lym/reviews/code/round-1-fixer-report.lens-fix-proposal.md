```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out (F2, F3, F5, F6, F7).

Proposals challenged: F2, F3, F5, F6, F7. I found no breakage for F2, F3 or F6.

1. **LOW**: F5, `docs/gate-farm.md`, the sentence "they run on the hub's machine while no farm is up, when the call's own `--host` names it, or when a bar or a failed farm attempt keeps a tier run there."
   The list still misses a case. An upkeep call with `--host auto` names neither machine, and with a farm up the weighing can keep its tier run on the hub. That is neither a bar nor a failed farm attempt.
   Evidence: `gateHost` (`internal/gatecli/farmroute.go:254-257`) returns the call's own `--host`. The `farmdoc.go` Farm section says "auto weighs the two machines". The preceding doc sentence, "go to the farm whenever one is up, whatever `beam.gate_host` and a tier's `farm: false` say", has the same gap for `--host auto`.

2. **LOW**: F7, `_lym/landing/summary.md`, `**Door:** one-way`.
   The new value contradicts the format's own definition. `contracts/specs/loom-final-summary-spec.md` says Door is "`one-way` when a revert of the landing commit does not undo the change's effect, and `two-way` otherwise". Its one-way cases are a record or board format another binary reads, a config reinterpretation `hubreconcile` applies, deleted data and anything pushed outward. This diff is none of those, and a revert restores the old placement, as the review itself says.
   The conflicting source is `contracts/stencils/loom/loom-rubric-code-review.md`, which makes `two-way` a finding when the diff "changes what a config setting means". I found no non-test Go code under `internal` that acts on the door value beyond validating it and rendering the template text in `landingshed/beamdescribe.go`.

Tool calls:
1. Grep for "one-way" in `contracts` and `docs`, to find the door definition, which my context lacked.
2. Read the Merge danger part of `loom-final-summary-spec.md` and of `loom-rubric-code-review.md`, and grepped `internal` for door mentions; none of these were in my context.
3. Grep for code reading `DoorOneWay` or `.Door` in `internal`, to see whether the door value changes behaviour, which my context did not show.

I created no throwaway repositories.
