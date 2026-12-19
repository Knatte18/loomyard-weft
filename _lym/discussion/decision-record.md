## Goal

````markdown
Imported from [issue #508](https://github.com/Knatte18/loomyard/issues/508).

## What happened

Two runs halted `blocked` (anomaly `escalation-to-human`) because a tier1 package passed all its tests but rose a fraction of a CPU second past its cost baseline.
Lym stopped with "No rerun or fixer mends it" and sent the run to a human.

Run `halt-note-flattens-stop-report`, Darn-Write:

```
tier1 github.com/Knatte18/loomyard/internal/loomshed rose past its cost baseline on septim: CPU seconds 7.2, 0.1 past the 7.1 a baseline of 4.7 allows
```

The same run's log shows `PASS`, `ok ... internal/loomshed 25.242s` and `lym test cost: {... "user_seconds":4.8014,"system_seconds":3.078087}`, and the gate line reads `discovered 1220 passed 1220 failed 0`.

Run `dobby-runs-in-process`, Code-Burler-Fix round 2, four packages at once:

```
internal/battencli: CPU seconds 46.8, 2.9 past the 43.8 a baseline of 29.2 allows
internal/beamcli: CPU seconds 18.8, 0.4 past the 18.4 a baseline of 12.3 allows
internal/fabriccli: CPU seconds 23.3, 0.1 past the 23.2 a baseline of 15.5 allows
internal/shedverbs: CPU seconds 3.1, 0.1 past the 3.0 a baseline of 2.0 allows
```

## Why it is abnormal

Three of the five overshoots are 0.1 s, and the largest is 2.9 s on a 43.8 s allowance.
CPU seconds are a noisy measure on a loaded shared host, and the budget check fails the run on the first sample past the allowance.
A halt to a human for a 0.1 s overshoot of a measured, noisy quantity costs a whole review or fix round and a manual `lym loom resume`.
The `dobby-runs-in-process` run was already in its second fix round when this stopped it.

## What to do

- Re-measure a package that is over its allowance by a small margin before it fails the gate, and fail it only when the repeated samples stay over.
- Or give the allowance a noise floor, such as an absolute slack in CPU seconds added to the ratio.
- Say in the halt note which of the two applies, so the operator can tell a real rise from noise.

Provenance: halt-note-flattens-stop-report/loom-halt.md, dobby-runs-in-process/loom-halt.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - host-baseline-test-row-not-discriminating (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
