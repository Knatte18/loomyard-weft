## Goal

```markdown
## What was seen

`loomcli-tier1-speed` landed as `83b144d63`.
Its tier1 measurements of `internal/loomcli` ran at loads of 15 to 34, where the spread within each side was wider than the cut,
so whether the package meets its 15 s target is not shown.
The per-scenario cut, from 7.3 s to 0.4 to 1.8 s, is shown.

Operator decision (2026-12-07): this machine is never quiet, so measure under the load it has, and do not wait for a quiet machine.

## Work

- Measure with `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v`,
  3 calls at the base `239b08d26` and 3 at `83b144d63`, interleaved base, after, base, after and so on: 6 calls in all, no others.
  Record the load at each call.
- Compare the sum of the per-test times on each side as well as the package wall time,
  since per-test times hide less of the load than wall time does.
- If the target is still missed, cut the remaining serial flows,
  the longest being `TestParentPush_PlainRunsOnThePrime` and the queued-Finalize flows,
  then measure the final commit the same way, 3 calls against 3 more at the base.
- Before leaning on `docs/research/speed/test-speed-remeasure-2026-12-07/report.md` for `TestParentPush_PlainRunsOnThePrime`,
  check its account against `internal/loomcli/parentpush_integration_test.go`, as that report asks.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-07): No further split; report the work-bound finding

Decision: Make no further split and skip the second batch of 6 calls. Commit the report: after the cut no serial flow exceeds 15 s, the package wall is bound by total test work over the parallel slots, and the next cut is less fixture work per flow (fewer pair and hub setups), not more splits.

Rationale: The 6 calls show no serial chain over 15 s; splitting the queued-Finalize flows adds hub copies and more total work, and with no new commit a second batch measures nothing new.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
