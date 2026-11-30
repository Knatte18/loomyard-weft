## Goal

```markdown
## Seen

`run-watch-no-landed-line` (2026-11-30, darn speed) took 1m38s from start to Run-Shed.
Its batten rows, from `lym batten status`:

| Row | Started | Done |
| --- | --- | --- |
| Worktree-Create | 19:17:00 | 19:17:36 |
| Seed-Child | 19:17:59 | 19:17:59 |
| Open-Window | 19:18:09 | 19:18:10 |
| Seed-IDE | 19:18:33 | 19:18:33 |
| Open-IDE | 19:18:38 | 19:18:38 |

The rows themselves take about 40 s, Worktree-Create almost all of it.
The rest, about 55 s, is idle gaps of 10 to 23 s between rows.

## Cause

A batten pass ends after a row, and nothing wakes dobby to give the next one.
`planPass` in `internal/dobbyengine/passes.go` ignores a status write that is not later than the run's last pass exit,
so the pass's own writes never trigger the next pass.
A pass exit is no file event, so the loop in `internal/dobbyengine/loop.go` sleeps until its probe timer:
`wait = max(wait, d.probe, wakeFloor)`, with `notice_probe_s` defaulting to 30 s.
Each gap is the rest of that 30 s cycle, on every pass boundary, not only at startup.

## Fix (operator, 2026-11-30)

Dobby drives the run step by step with no idle gap:

- When a pass dobby spawned exits, dobby wakes its own loop at once, as a watch event does.
- That tick reads the exit and plans the run's next pass, so the next row starts at once.
- The probe timer stays as the fallback for changes dobby did not cause.
- A test shows that a pass exit starts the next pass without waiting for the probe interval.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - advanced-trigger-exit-code-arms-untested (class design, severity MEDIUM, open in rounds 1)
  - bug-fix-missing-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
