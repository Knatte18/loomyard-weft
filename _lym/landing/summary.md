# The board README shows the park an open entry stands under

The rendered board README showed nothing of a park.
A parked task read like any other draft or released task, though `list --text` already marks it.

An open entry under a park, as `Parks` answers it, now shows the park in the README:

- An entry parked on its own shows `**Parked**: <reason>` as a bullet in its entry cell, ahead of its brief.
- An entry parked by its project shows `**Parked** by <project link>` in the same place, linking that project's board file.
- A project's facts line shows the park it stands under after its lane, before its owner.
  Its own park reads `**Parked**: <reason>`; a park inherited from a parent project reads `**Parked** by <link>`.
- A done entry shows no park, since a park only holds a release.

`boardView` now holds a `Parks` built from the board's entries, and `entryCell` became a method of `boardView` so it can read it.
Every table that renders an entry cell (running, ready, waiting, draft and note tables) goes through it.
`doc.go` describes the new marks.

The project-body heading helpers (`projectBodyLines`, `forEachBodyHeading`, `codeFence`, `atxHeading` and their constants)
moved unchanged from `render.go` to the new `renderbody.go`, to keep `render.go` under its length ratchet.
The ratchet entry in `cmd/lym/filelength_test.go` is lowered to match.

`TestRender_ParkMark` pins an own park with its reason, a member linking its parked project,
a project's own park on its facts line, and no mark on an unparked entry.

## Merge danger

**Door:** two-way
**Blast radius:** board
