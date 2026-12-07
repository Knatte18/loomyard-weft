# Lead a parked entry's README title with a parked code span

A park on an entry showed in the README only as a `• **Parked**: <reason>` line under the bold title.
That line is easy to miss, while a draft stands out because its entry cell opens with a `draft` code span.

The README's entry cell (`entryCell` in `internal/boardengine/render.go`) now leads the title with a `parked` code span
whenever a park holds the entry, whether its own park or its project's.
A parked draft shows both spans, `draft` first, then `parked`.
The reason line under the title stays as it was.

## Design decisions

- The tag shows exactly when the park line shows: both come from the one `parkText` answer,
  so a done entry, which a park no longer holds, carries neither.
- The tag is a named constant, `parkedTag`, beside the existing `parkedLabel`.
- A project's facts line keeps its own park statement and gains no tag, since the change concerns the entry cell.

## Tests

`TestRender_ParkMark` now pins how each entry cell opens:
`parked` before an entry under its own park and before a member of a parked project,
`draft` `parked` before a parked draft, and a bare title for an unparked entry.

## Merge danger

**Door:** two-way
**Blast radius:** board
