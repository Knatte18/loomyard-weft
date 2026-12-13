# Let the triage agent title a bundle it merges

When the triage agent bundled several notes into one task,
the task kept the title of the note `lym board merge` kept, which named only that note's defect.
The agent could not fix this itself: the board's triage strand guard refused any title change in a create write,
and the agent's prompt named no title to set.
A bundle either went out misnamed or was escalated.

## What changes

- The triage strand guard in `boardengine` now passes a `title` change in a create write
  that folds in other notes of the listing.
  A create write of one note alone is still refused when it changes the title.
  The guard's general way forward states the title rule for both shapes.
- The triage agent's prompt in `dobbyengine` tells the agent that a bundle's merge `upsert` sets a `title`
  covering every note in the group, and that a group of one note keeps its title.
- The package docs of `boardengine` and `dobbyengine` state the same rule.

## Design decisions

- The guard allows a title change only in a write that also removes other notes,
  so the board enforces that a group of one note keeps its title.
  It does not check the new title's wording: that a title covers every note rests on the prompt.

## Tests

`TestTriageStrandGuard` gains two rows.
`MergeTitlingTheBundle` merges a listed note into another with a new title and reads the title back.
`TitleOfAGroupOfOne` retitles a single note in its create write and expects a refusal that names the title.

## Merge danger

**Door:** two-way
**Blast radius:** board
