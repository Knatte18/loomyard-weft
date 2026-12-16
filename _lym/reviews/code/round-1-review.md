---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/beammodes_test.go:72
    summary: "The case DonePlainProjectOwnAccountFieldIsNotShown can no longer fail, since the README it reads now holds no row for a done project."
    fix: "In TestRenderToDisk_ShowsTheAccounts, remove the table case DonePlainProjectOwnAccountFieldIsNotShown, the fixture entry with slug done-group, and the variable done, which only that entry uses. In the test's doc comment, change \"A task, note or done plain project the modes lack shows no account\" to \"A task or note the modes lack shows no account\". The dropped assertion stays held by the subtest MarkdownBoardFilesListNoDoneEntry in view_test.go, which asserts that a done project has no row in README.md, and so no account cell. Unverified: that this subtest fails once the done filter in entrySections is removed; it was read, not run against broken code."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/boardengine/view.go:31
    summary: "The edited BoardView comment says every placement of an open entry is the README's, but an open task or note in a done project stands under that project in the projection and nowhere in the README."
    fix: "In the doc comment of BoardView, replace the line starting \"Every placement of an open entry in it\" with two lines: \"An open entry's section, owner and unmet dependencies, and an open project's parent, are the ones the markdown board files show.\" and \"An open task or note in a done project stands under that project, which the README leaves out.\" In the same file, change the comment of ViewEntry.Section to \"Section is the section an open entry stands under in its project's board file, and Done for a done one.\""
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/layer.go:198
    summary: "RenderOrder's doc comment calls its order README order and ends it with the done entries, which the README no longer lists."
    fix: "In the doc comment of RenderOrder, change \"RenderOrder returns tasks in README order.\" to \"RenderOrder returns tasks in the board's render order, whose open entries the README shows.\" Leave the lines after it, which still describe the order correctly."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/boardengine/view_test.go:2
    summary: "The file header says the file covers board-data.js, the entry revisions and Board.View, but the diff adds a subtest over the markdown board files."
    fix: "In the file header of view_test.go, after the line starting \"It covers board-data.js\", add the line \"It also covers that the markdown board files of the same render list no done entry.\""
---

The diff makes the change the goal asks for.
`entrySections` is the only place the README and the project files list tasks and notes, and it now drops done entries before it builds any section.
Sub-projects come only from `childProjects`, which skips done projects and keeps an open project under a done one beneath the root.
The settings table reads its beams through `childProjects` too, so no done beam gets a row there.
`lym gate test ./internal/boardengine ./cmd/lym` ran on this tree at tier0: 1760 passed, 0 failed, 30 skipped.

### [LOW] A done-project account case that can no longer fail

**Location:** `internal/boardengine/beammodes_test.go:72`

**Issue:** The case asserts that `README.md` lacks the account `F` of the done project `done-group`.
Before the diff that project had a row in the `Done` table, and `table` filled its Account cell through `accountCell`, so the case guarded that cell.
The README now has no such row, so the case passes whatever `accountCell` does.
The test's doc comment still presents a done plain project as a covered case.

### [LOW] BoardView's comment overstates agreement with the README

**Location:** `internal/boardengine/view.go:31`

**Issue:** The edited comment says the section and parent project of every open entry are the README's.
In `viewFixture`, the open task T10 belongs to the done project P3.
The projection places it under P3, as `EntriesStandInTheirProjectAndSection` asserts, while the README shows neither P3 nor T10.
Only `project-gamma.md` lists it.
The comment on `ViewEntry.Section` has the same gap.

### [NIT] RenderOrder still describes README order with done entries

**Location:** `internal/boardengine/layer.go:198`

**Issue:** The comment calls the order README order and then places done entries last.
The order is still right for the listings and the view projection, but the README no longer shows its last part.

### [NIT] The test file's header leaves out the new subject

**Location:** `internal/boardengine/view_test.go:2`

**Issue:** The header limits the file to the view projection, and `MarkdownBoardFilesListNoDoneEntry` tests the markdown board files.
The diff updated the test function's comment but not the header.

## Rejected

- `board-data.js` and `board.html` keep a `Done` section: the goal names the README and the project files, and its "no row anywhere" reads within that subject. The change description states the choice.
- `README.md` no longer leads to an open task or note directly in a done project: this follows from the goal's "A done project gets no row anywhere", and the change description states it.
- The file of an open project under a done one still names the done project in its `Under:` link: this is the link up to the parent's file, not a row or a listed entry, and that file still renders.
- The done project's own file still renders, with the project in its heading: the goal removes rows and listed entries, not the file, and the up link above needs it.
- The new subtest checks needles that some of its files could never hold, such as T11 in `README.md`: read against the old code, each needle matches the old render of at least one of the three files, so the subtest would fail there.
