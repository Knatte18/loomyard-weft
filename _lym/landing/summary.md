# The board README shows the park each open entry stands under

A parked entry looked like any other draft or released task in the rendered board files,
though `board list --text` shows the park on its row.
The README and the per-project board files now show it as well.

- An open entry under its own park gets a `**Parked**: <reason>` bullet right under its title in its entry cell.
- An open member of a parked project gets `**Parked** by [<handle> <title>](project-<slug>.md)`, linking the project's board file,
  so the reader sees which project holds it.
- A project's facts line, in its README section and in its own file's header, names the park the project stands under the same way.
- A done entry shows no park: a park only holds a release, so it says nothing about finished work.

The park is read through `Parks`, the same resolver the listing and the release refusal use,
so the README and the listing agree on which park an entry stands under.

## Design decisions

- `entryCell` became a `boardView` method so it can read the board's parks;
  the view holds one `Parks` built from the rendered entries.
- `render.go` sits over the file-length cap and may only shrink.
  The project-body heading helpers (`projectBodyLines`, `forEachBodyHeading`, `codeFence`, `atxHeading`) move unchanged to `renderbody.go`,
  and the ratchet entry for `render.go` drops from 1164 to 1110.

## Tests

`TestRender_ParkMark` renders a parked project with a member, a task under its own park and an unparked task.
It checks that each row and the project's facts line show the expected park text, and that the unparked row shows none.

## Merge danger

**Door:** two-way
**Blast radius:** board
