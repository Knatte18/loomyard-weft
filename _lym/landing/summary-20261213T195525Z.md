# Let the triage agent title a bundle it merges

When the triage agent bundled several notes into one task, the task kept the title of the one note `lym board merge` kept, which named only that note's defect.
The agent could not fix this itself: the board's triage strand guard refused any title change in a create write, and the agent's prompt named no title to set.
So a bundle either went out misnamed or was escalated to the orchestrator.

## What changes

- `internal/boardengine/triageguard.go`: `judgeTriageCreate` now passes a `title` change in a create write that folds in other notes of the listing.
  A create write of one note alone is still refused when it changes the title.
  The guard's general way forward names the title rule for both shapes.
- `internal/dobbyengine/triageagent.go`: the create write in `triageAgentWrites` tells the agent that a bundle's merge `upsert` sets a `title` covering every note in the group, and that a group of one note keeps its title.
- The package docs of `boardengine` (the triage strand section) and `dobbyengine` (the triage agent section) state the same rule.

## Design decisions

- The guard ties the title change to a write that removes other notes, so the rule "a group of one note keeps its title" is enforced by the board, not only asked of the agent in its prompt.

## Tests

`TestTriageStrandGuard` gains two rows:
`MergeTitlingTheBundle` merges a listed note into another with a new title and reads the title back; it was refused before the fix.
`TitleOfAGroupOfOne` retitles a single note in its create write and expects the refusal naming the title.

## Merge danger

**Door:** two-way
**Blast radius:** board
