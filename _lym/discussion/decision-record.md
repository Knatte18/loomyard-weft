## Goal

```markdown
## Seen

The README's task tables, from `board-readme-views` (`62f846495`), have both an After column and a Queue column.
For a task waiting on open dependencies, Queue reads `after T18, T22`, the same entries After already lists (operator, 2026-11-30).
The queue number counts only dependencies: a released task an adopt hold holds keeps its number,
though the dobby treats it as held (`heldByEntry`, `internal/dobbyengine/starts.go`).

## Operator decision (2026-11-30)

A queue position is a number. The Queue cell holds the task's start number and nothing else.

## Change

- A released task the dobby would start gets its number in start order.
- A task waiting on dependencies, or held, gets an empty Queue cell; After already says what it waits for.
- A released task with an adopt hold counts as held in the start-order count (`startOrder`, `internal/boardengine/render.go`),
  read through boardengine's `Owners.HoldOf` over the owners the render already loads, so it gets no number.
  A pause entry and another machine's ownership stay outside the render.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bug-fix-root-cause-trailer-missing (class design, severity MEDIUM, open in rounds 1)
  - overview-queue-cell-stale (class consistency, severity MEDIUM, open in rounds 1)
  - start-order-adopt-hold-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
