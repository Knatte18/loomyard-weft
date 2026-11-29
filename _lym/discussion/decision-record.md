## Goal

```markdown
## From note `gate-runs-retention`

### Seen (2026-11-29, Neve)

`_bolt/.lym/gate/runs` held 13 GB of per-tier run logs and envelopes, the oldest from 2026-11-15.
`lym cleanup` lists no segment for them, so nothing ever removes them.

### Idea

Give gate run files a retention bound like the trace logs' and add them to `lym cleanup`'s `logs` segment,
keeping what `lym gate report` needs for its window.

## From note `go-build-cache-bound`

### Seen (2026-11-29, Neve)

`~/.cache/go-build` held 298 GB; 134 GB of it was written or used in the last 24 hours.
Go trims only entries unused for five days, so with many worktrees building at once the cache can reach several hundred GB.
The orch removed entries unused for a day by hand (`find ~/.cache/go-build -type f -mmin +1440 -delete`), which freed 170 GB.

### Idea

Find why the gates write so much new cache per day, such as per-worktree paths, flags or env that defeat sharing between worktrees,
and add a bounded trim of the cache to `lym cleanup` or to the dobby, for entries unused past a set age.

```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - buildcache-no-go-command-skip-untested (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-blast-radius-too-narrow (class consistency, severity MEDIUM, open in rounds 1)
  - sweep-lists-failed-removals-as-removed (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
