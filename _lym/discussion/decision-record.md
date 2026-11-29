## Goal

```markdown
## Seen (2026-11-29, Neve)

The prime window's `lym batten overview` (pid 3189, up 5 days 19 hours) shows 28.9% CPU in `ps`, an average over its whole life, while eight runs are in flight.
`internal/statuspane/pane.go` polls the frame every 1 to 8 seconds (`initialWait`, `maxWait`).
Each frame in `internal/battencli/overview.go` builds everything again:
every run's shed status, the dobby view, the orch states and the beam parents.
Nothing in the frame source caches work between polls when nothing has changed.

## Idea

Profile one overview process under load, with `pprof` or a CPU profile written on a signal, to find the hot reads.
Then cache each input by the mtime of its file, or watch the files with `internal/fswatch`, so a poll where nothing changed costs almost nothing.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - codetip-cache-invalidation-untested (class design, severity MEDIUM, open in rounds 1)
  - headcontains-cache-invalidation-untested (class design, severity MEDIUM, open in rounds 1)
  - overview-profile-and-after-figures-missing (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
