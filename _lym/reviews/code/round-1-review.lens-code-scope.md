```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions** (the record's `## Goal` board body; the record has no `Added after Discussion` entries):
- **G1:** the README shows a park on the entry's own row, with its reason, as `list --text` does.
- **G2:** the README marks an entry parked by its project with that project's name.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| C1. `boardView.parks` field, built with `NewParks(entries)` in `newBoardView` (`render.go:400-428`) | G1, G2: `parkText` needs it to read the park |
| C1a. `board :=` … `return board` folded into `return boardView{…}` (`render.go:424-434`) | Forced: an in-place tidy of the struct literal C1 edits, with no change in behaviour. No finding. |
| C2. `entryCell` becomes a `boardView` method and adds the park bullet; every call site updated: running and waiting tables, note tables, Done rows (`render.go:685,688,725,735,738,898-915`) | G1 and G2 for entry rows |
| C3. `parkedLabel` and `parkText` (`render.go:917-934`): own park → `**Parked**: &lt;reason&gt;`; a project's park → `**Parked** by &lt;projectLink&gt;` | G1 (reason) and G2 (the link text is the project's handle and title, so it names the project) |
| C4. `projectFacts` appends `parkText`, doc comment updated (`render.go:524,541-543`) | G1 and G2 for projects, which have no row of their own; the facts line stands in for it |
| C5. Heading helpers moved to `renderbody.go`; `render.go` ratchet entry lowered from 1164 to 1110 (`renderbody.go`, `filelength_test.go:33`) | Forced: `render.go` is on the `PATTERN-file-length` ratchet and may only shrink, so C1–C4's added lines needed room. The commit message states this. |
| C6. `doc.go:179-180` paragraph | Forced: the package doc describes the rendered columns and the facts line, which C2 and C4 change |
| C7. `TestRender_ParkMark` (`render_test.go:369-422`) | Forced test of C2–C4 |

**Decisions and what builds them**
- **G1:** C1, C2, C3, C4 (with C6 and C7).
- **G2:** C1, C2, C3, C4 (with C6 and C7).

**Findings:** none.

`parkText` hides the park on a done entry, while `list --text` (`internal/boardcli/text.go:96-102`) prints it on every row. I did not count this as a scope gap. The goal's complaint (`decision-record.md:6-7`) concerns parked draft and released tasks, and "as `list --text` does" qualifies showing the reason on the row. Whether the hiding is correct belongs to the correctness lens and the handler.

Tool calls: none. I created no throwaway repository.
