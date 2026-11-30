# Closed-scope review brief names the bug-entry decision exception

`closed-scope-brief-bug-entries` · Note · bug, shed, stencil

## Seen

In `burler-fixer-stencil-fixes` Code-Review round 1 (F1), a decision-class finding asking for a "No test seam" or "No bug fixed" record reached the parent through a brief saying `lym loom decision add` refuses once the scope is closed and that every call goes to a board note.
`lym loom decision add` still takes exactly those two bug entries after the scope closes.
The run accepted the gap, since its record limited it to stencil wording.

## Idea

- In the closed-scope branch of `answerRoute` (`internal/shedadapters/bouncerdecision.go`), add that a finding asking only for a bug entry's "No test seam" or "No bug fixed" record is still recorded with `lym loom decision add <slug> --by parent`; keep the board-note route for every other call.
- Correct the `scope_closed` comment in `contracts/recipes/jacquard-recipe.yaml` the same way.
- Add the test row the change needs.
