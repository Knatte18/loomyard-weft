## Goal

```markdown
## Question

How long does each gate tier take over the whole tree now, on Neve alone and on Septim,
and is that lower than before the gate-speed work?

## Calls

The writer runs each call from its own pane in the task worktree, at once, with no wait for a quiet machine:

1. `lym gate test --tier 0 --no-carry --host local`
2. `lym gate test --tier 1 --no-carry --host local`
3. The same two with `--host farm`, which run on Septim.

Four calls, one repeat each, no other inputs.
`--no-carry` keeps a green run of the unchanged tree from skipping a tier.

Tier 2 is not called, since the hub's gate refuses a run's agents a whole-tree tier 2 call.
Its figures come from `lym gate report`: the newest whole-tree finalize records on each host that ran tier 2.

## Report

A file under `docs/research/` with one row per tier and host: wall seconds, tests run, CPU seconds,
and the load during the call: the other runs going and the load average on that host.
Compare with the earlier figures `lym gate report` holds for whole-tree calls before 2026-12-16,
naming the records it compares and saying where the load makes the comparison weak.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Whole-tree calls take --all, one extra repeat per farm fallback

Decision: The four calls take --all: lym gate test --tier 0|1 --all --no-carry --host local|farm, one at a time. A --host farm call that falls back to local or comes back farm-throttled may be repeated once; no other repeats.

Rationale: Without --all a tier call runs only the diff scope, not the whole tree the Question asks for; a farm fallback measures the wrong host, so one repeat keeps the comparison valid.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - neve-cpu-cells-missing (class scope, severity MEDIUM, open in rounds 1)
  - tier1-comparison-omits-network-module (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
