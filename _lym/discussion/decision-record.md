## Goal

```markdown
## Seen

`lym report cost` prices landed runs only per recipe and profile cell, as a fixed cost plus a cost per 100 lines.
It cannot say which role or model the money goes to,
so finding the next saving takes a hand-written walk over the archive tags' usage records.
Those records already hold what a split needs: each `session-*.json` carries row, role, model, tokens and `cost_usd`.

## Aim

`lym report cost` also gives the window's spend split by role and by model, and by role and model together:
for each, the runs it appears in, its total cost, its share of the window's cost and its mean cost per run.
The split reads the same runs and window as the existing cells, `--since` included,
and appears in both the JSON and the markdown output.
A fork session counts under its own role, so lens and check forks show apart from the reviewer's main session.

## Out of scope

No change to how the existing recipe and profile cells are computed.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-13): Split by session role only

Decision: The report splits the window's spend by the session record's role and model as RecordSessionUsage writes them today; fork transcripts count under their parent session's role, as they are tallied now. The Aim's clause that a fork counts under its own role is dropped from this run: the usage record writer does not change.

Rationale: The records hold no fork identity, so the fork split needs a change to the usage writer and new role names, which widens the run; the narrower reading keeps the run to the report. A fork split in the usage records is filed as its own note.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - partly-priced-session-dollars-misdescribed (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
