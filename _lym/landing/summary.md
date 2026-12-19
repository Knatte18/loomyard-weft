# Add a second of noise slack to the package CPU cost allowance

A touched test package's CPU time now counts as past its cost baseline only above
`baseline × gate.package_cpu_factor + 1 s`.
Before, the allowance was the larger of `baseline × factor` and `baseline + 1 s`,
so at the default factor of 1.5 a baseline over 2 s left no slack beyond the factor,
and a fraction of a second of sampling noise on a shared host could fail a run whose tests all passed.

The line reporting a cost finding now also says:

- whether the re-run measured every rise past its allowance again, or could not measure every rise again;
- for a CPU rise, that the allowance holds 1 s of slack for noise.

Closes #508

## Design decisions

- The slack is added on top of the factor, to every CPU allowance.
  It is the constant `gateslot.CPUSlackSeconds`, not a config key.
- The existing single re-run of a package past its baseline is unchanged; no further samples are taken.
- Of the five overshoots the issue reports, the four of 0.1 to 0.4 s fall within the new allowance.
  `internal/battencli`, at 46.8 s against a baseline of 29.2 s, is still over the new allowance of 44.8 s.
- `CostOverrun` gains a `repeated` field, omitted when false.
- `CPUMeasure` and the slack constant live in `gateslot`, so the finding line and the ratchet use the same values.

## To check by hand

- Whether the case "the same CPU time on a machine whose own baseline allows it passes"
  in `internal/gatecli/budget_test.go` discriminates between the two hosts' baselines:
  its 8 CPU seconds must pass against `septim`'s allowance of 10 and be over `neve`'s allowance of 7.

## Merge danger

**Door:** two-way
**Blast radius:** gate
