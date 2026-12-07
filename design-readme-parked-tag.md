# The board README leads a parked entry's title with a parked tag

`readme-parked-tag` · Task · enhancement, board · starting · Worktree-Create

## What was seen (2026-12-07)

The board README shows a park as a `• **Parked**: <reason>` line under the task's bold title.
It is easy to miss: a draft task is far easier to spot, since its title cell opens with a `draft` code span.

## Operator decision (2026-12-07)

A parked entry shows `parked` the way a draft shows `draft`: as a code span before the title, in the README's entry cell.

## Work

- In the README render (`entryCell` in `internal/boardengine/render.go`), lead the title of an entry that stands under a park,
  its own or its project's, with a `parked` code span, as a draft is led with `draft`.
  A parked draft shows both.
- Keep the reason line under the title as it is.
- Update the render tests that pin the entry cell.
