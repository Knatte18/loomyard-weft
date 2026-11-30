# Board README: the Queue cell holds only a start number

The task tables in the board README and the project files show a Queue column beside the After column.
A task waiting on open dependencies read `after T18, T22` in its Queue cell, repeating the entries its After cell already lists.
A released task that an adopt hold holds still got a start number, although the dobby does not start a held task.

## What changes

**Queue cell** (`internal/boardengine/render.go`).
The cell holds a released task's start number within its parent and nothing else.
A task with no start number gets an empty cell:
one a pending dependency holds, one an adopt hold holds, and one its parent's open front task holds.
The After column still names the dependencies a task waits for.

**Adopt holds in the start order.**
`startOrder` now skips a released task that one of the board's adopt holds holds, judged through `Owners.HoldOf`.
It numbers the remaining tasks as before, so a held task takes no number and the tasks behind it move up.
An adopt-fix hold still lets its own fix task through, as `HoldOf` defines.

**Render signatures.**
`Render` and `RenderToDisk` take the board's holds after the prime owner,
and every board write passes the store's holds: the write critical section, the replay, and the owner, hold and registry writes.
`renderOwnerWrite` takes the store, since all its callers held one.
The start order is now computed only in `renderFiles`, since the view projection never read it.
The `startHolds` map and the `after` prefix are gone.

The package doc's release-queue section states the new cell contents.

## Design decisions

- A pause entry and another machine's ownership still take no number away, because the render reads neither.
- `Owners.HoldOf` is called over an `Owners` that carries only the holds.
  The render's own `Owners`, built from the entries for the Owner column, records no holds,
  so passing the holds separately keeps the owner lookup unchanged.

## Tests

The package's tests and benchmark only gain a `nil` holds argument.
The Queue column is read only by people, so no test pins its contents.

## To check by hand

- Render a board with a task an adopt hold holds and read the Queue column: that task's cell is empty and the next task takes its number.
- A task waiting on a dependency shows an empty Queue cell and its dependency in After.

## Merge danger

**Door:** two-way
**Blast radius:** board
