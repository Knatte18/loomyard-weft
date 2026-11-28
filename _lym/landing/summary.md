# research: measure the effect of the test-speed cuts under the same load

Adds a report on whether the test-speed cuts shortened the test runs of the packages they changed.
`ea00087ec` (before) and `e9a8aa10f` (after) were timed on the same heavily loaded machine, before and after in turn.
Documentation only: `docs/research/speed/test-speed-effect-2026-11-28/report.md`, its `calls.tsv`, and an index line.

## Findings

- The five tier1 calls took 2.52 minutes of wall time before and 1.40 after, 45 % less.
- `internal/battencli` fell from 44.4 s to 16.8 s and `internal/webstercli` from 24.3 s to 10.6 s.
- The parallel rows show in per-test times in `internal/gatecli` (including the .NET red-first test),
  `internal/battencli` and `internal/webstercli`.
- tier0 fell from 39.2 s to 26.3 s, which is not evidence of a cut.
- The pre-build of `lym` on demand and the PR-Review tests over real reed are not measured.

## Design decisions

- Each package, tier and side ran once, in the order before then after, so there is no mean over repeats.
  The spread across five packages stands in for repeats, and the size of any one package's gain is uncertain.
- The load is recorded when each call was issued, not when its tests started after the wait for a slot.
- The "after" tree holds every commit since the "before" tree, so the differences are not the cuts' alone.

## Merge danger

**Door:** two-way
**Blast radius:** docs
