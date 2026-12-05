## Goal

```markdown
## Seen (operator, 2026-12-05)

When an orch or beam is restarted and lym resumes the orch's recorded session, so the session keeps its context,
the session still gets the full start injection again: the role, the skill list, templates and the rest.
That repeats what the context already holds and spends tokens on every restart.

## Idea

On a SessionStart whose source is `resume`, lym's hooks inject nothing the session already read:
no order to read the role and the note, no skill loading line.
At most one short line says the session was resumed and what changed since, if anything, such as a new handoff note.
A start whose source is `startup`, `clear` or `compact` keeps today's injection.
Part of what a resume shows may come from Claude Code itself, such as its skill and tool listings;
the task finds which part is lym's and changes only that, and says which part lym cannot change.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - resume-mid-clear-cycle-skips-role (class design, severity MEDIUM, open in rounds 1)
  - role-change-report-consumed-by-unread-renders (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
