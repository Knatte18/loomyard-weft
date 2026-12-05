## Goal

```markdown
## Seen (operator, 2026-12-05)

The operator told the orch to park the five python tasks until lym is language-agnostic enough.
The board refused: "the session ly:orch cannot park entry ... only the operator parks an entry or lifts a park" (`internal/boardengine/park.go`).
So the operator had to type the board writes by hand, which takes away much of the point of `parked`:
the operator decides in chat, and the orch is the one who writes the board.

## Idea

Let the orch strands, `orch` and the numbered orch roles, set and lift `parked`, on the operator's word, as they write every other board field.
Keep the refusal for every other session: run agents, the triage agent, the intake agent and the dobby.
The full-autonomy release pass still skips a parked entry, so a park the orch sets holds against its own later releases.
The orch's texts and the board skills say the orch parks and lifts only on the operator's word.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - stale-park-comments-name-only-operator (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
