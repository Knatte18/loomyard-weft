## Goal

```markdown
## Seen (2026-12-01)

Gate run records of 2026-11-30 and 2026-12-01 (`_bolt/.lym/gate/runs/`):
a darn run spends about 23 minutes in gate runs before it reaches Finalize,
12 in Darn-Write's verify gates, 6 in Code-Burler-Fix's and 5 in agents' own calls, against 7 in Finalize.
Darn-Write made 449 gate calls over 57 runs.

The time sits in the computed scope of the `diff` gate keys (`internal/gatecli/scope.go`, `computeScope`):
`impactset.DeriveTargets` takes the changed packages and every package whose build or tests reach them.
Since most packages reach fabric and loom, nearly every call runs the heaviest packages whatever it changed:

| Package | Tier | Calls it ran in | Median |
| --- | --- | --- | --- |
| `internal/fabricengine` | 1 | 141 | 153 s |
| `internal/loomcli` | 1 | 151 | 60 s |
| `internal/gatecli` | 1 | 144 | 46 s |
| `internal/loomcli` | 2 | 129 | 84 s |
| `internal/fabricengine` | 2 | 124 | 84 s |

Guard and explicit-target calls take seconds; the computed tier1 calls take 2.5 to 3 minutes at the median.

On 2026-12-01 the operator dropped tier2 from the hub's `darn-write` gate key (`tiers: [0, 1]`); Finalize still runs tiers 0 to 2 over the whole tree.

## Change

The gate keys a run's agents use before Finalize, `darn-write` and `code-burler-fix`, run the changed packages alone,
without the packages that depend on them, as the card key already does for a webster card (`ownOnly` in `computeScope`).
The packages that depend on the change, and the whole tree, are left to Finalize's gate key, which runs scope `all`.
The guard step keeps running as it does now.

How the narrowing is chosen is the run's call: a new gate key scope value, a key setting, or a change of what `diff` means for those keys.
The hub's `gate.yaml` and its documented defaults change with it.

## Aim

A Darn-Write or fixer gate call that changed no heavy package runs in well under a minute.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - reinterpretation-outside-contract (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
