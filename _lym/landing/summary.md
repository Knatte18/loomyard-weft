# Board README: the Queue cell holds only a start number

The task tables in the board README and the project files show a Queue column beside the After column.
A task waiting on open dependencies read `after T18, T22` in its Queue cell, repeating the entries its After cell lists.
An adopt hold holds every released task of the board, apart from an adopt-fix hold's own fix task.
Those held tasks still got start numbers, although the dobby does not start a held task.
The cause of the second: `startOrder` counted only pending dependencies and the open front task,
and the render was never handed the board's adopt holds.

## What changes

**Queue cell** (`internal/boardengine/render.go`).
The cell holds a released task's start number within its parent and nothing else.
A task with no start number gets an empty cell,
including one held by a pending dependency, an adopt hold or its parent's open front task.
The After column still names the dependencies a task waits for.

**Adopt holds in the start order.**
`startOrder` now skips each released task that the board's adopt holds hold, judged through `Owners.HoldOf`.
Under an adopt hold no released task gets a number.
Under an adopt-fix hold only its fix task can get one.

**Render signatures.**
`Render` and `RenderToDisk` take the board's holds after the prime owner, and every board write passes the store's holds.
`renderOwnerWrite` takes the store instead of the store's tasks and prime owner.
The start order is now computed only for the board files, since the view projection does not read it.
The `startHolds` map and the `after` prefix are gone.

The package doc and `docs/overview.md` state the new cell contents.

## Design decisions

- A pause entry and another machine's ownership take no number away, because the render reads neither.
- `Owners.HoldOf` is called on an `Owners` that carries only the holds.
  The render's own owner lookup, built from the entries for the Owner column, is unchanged.

## Tests

`TestStartPlaces` pins the start places under no hold, an adopt hold, an adopt-fix hold and a pending dependency,
through a test-only seam, `StartPlaces`.
It also checks that the README `RenderToDisk` writes differs under an adopt hold.
No test pins the Queue column's layout, which only people read.
The other tests and the benchmark gain a `nil` holds argument.

## To check by hand

- The `Root-Cause:` trailer for the bug fix was added, on a commit separate from the main change:
  confirm that it names the cause given above.
- The Queue cell description in `docs/overview.md` was updated:
  confirm that its board paragraph says the cell holds a start number only, and is empty for a held task.
- A test for adopt holds in the start order was added, `TestStartPlaces` in `internal/boardengine/render_test.go`:
  confirm that it covers what `startOrder` in `internal/boardengine/render.go` does with them.
- Render a board with an adopt-fix hold and read the Queue column:
  only the fix task can be numbered, and the other released tasks have empty cells.
- A task waiting on a dependency shows an empty Queue cell and its dependency in After.

## Merge danger

**Door:** two-way
**Blast radius:** board
