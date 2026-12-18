## Goal

```markdown
## Seen

The raddle run of `tent-grants-by-c0d30c-decisions` (2026-12-18) needed its part to wait on the tenter hub's `ten:release-v0-14-0`.
`raddle-propose` reported `depends-unknown`.
Its parser resolves a `depends_on` only against the proposal's parts, this board's entries and `board_checked` entries,
and `lym board get` returns no task for a `ten:` slug.
Listing the entry in `board_checked` passes the check, but Raddle-File then drops a `depends_on` on a `board_checked` entry that is not on the board, so the edge vanishes silently.
The run filed the part without the wait, and the orch added it with `lym board set-deps`.
That leaves a window where the part can start before the release exists.

## Idea

Let a proposal's `depends_on` take an entry of a hub `lym creel hubs` lists, named `<hub shortname>:<slug>`, as `lym board set-deps` already does.
Check it against that hub's board, and have Raddle-File write it through unchanged.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - filing-check-rereads-pruned-foreign-entry (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
