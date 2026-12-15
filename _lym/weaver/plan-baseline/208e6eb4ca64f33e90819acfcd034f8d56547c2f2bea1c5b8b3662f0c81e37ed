# Card 1 — board-view-fields

**Edit:**
- `internal/boardengine#ViewEntry`
- `internal/boardengine#ViewProject`
- `internal/boardengine#boardView.viewEntry`
- `internal/boardengine#boardView.viewProjects`
- `internal/boardengine#atCell`
- `internal/boardengine_test#viewFixture`
- `internal/boardengine_test#TestRenderBoardData`
- `cmd/lym#fileLengthRatchet`

**Create:**
- `plan:internal/boardengine#atText` -> `func atText(t Task) string`

**Extends:**
- `internal/boardengine/doc.go`

**Uses:**
- `internal/boardengine#Parks.Of`
- `internal/boardengine#ParentBeam`
- `internal/boardengine#aheadText`
- `internal/boardengine#boardView`

**Intent:** Give the view projection the README facts it lacks, so the Board panel needs no second read of the board.

`ViewEntry` gains these fields, each documented like the others:

- `Priority` (`priority`): the stored priority, empty for normal.
- `Profile` (`profile`): the task's run profile.
- `At` (`at`): for an entry in the Running section, `atText`; empty for any other.
- `Parked` (`parked`): the reason of the park the entry stands under, empty when none holds it or the entry is done.
- `ParkedBy` (`parked_by`): the handle of the project whose park it is, empty for the entry's own park.
- `DependsOn` (`depends_on`): every stored dependency slug, met or not, `[]` for none.
- `ParentBeam` (`parent_beam`): the slug `ParentBeam` returns over the rendered entries, empty for the prime.
  It tells which entries share one release queue.
- `Front` (`front`): the stored front flag, since a front task takes no queue move.

`ViewProject` gains `Owner` (`owner`), `Created` (`created`), `Beam` (`beam`), `Lane` (`lane`) and `Parked` (`parked`).
`Parked` is the project's own park reason or that of a project above it.
The root carries the prime owner as its owner and no other of these.

`atText` in `view.go` is `atCell`'s text without the table-cell escaping, and `atCell` becomes `cellText(atText(t))`.
`render.go` is over the length cap, so it only shrinks, and its entry in `fileLengthRatchet` drops to its new line count.
`board-data.js` carries the new keys too; `board.html` ignores keys it does not read.
`doc.go`'s passage on `board-data.js` names the added facts.

Tests stay in `TestRenderBoardData`, which is `tier0`.
The fixture gains a parked project with a member, an own park on one note and a profile on one task.
The projects row expects the new project values, and the stored-values row asserts each new entry field.
The added time is under 0.1 seconds.

**ImpactSummary:** Additive JSON keys on the projection; readers are `board.html`, the board server and this plan's panel, and no README output changes.
