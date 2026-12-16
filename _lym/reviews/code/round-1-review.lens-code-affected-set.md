```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the Done-section removal forces outside the lines it touches.

**Affected set, per change**

1. `entrySections` drops done entries, so README.md, `project-root.md` and `project-<slug>.md` have no Done table.
   - Callers: `projectBody` only, reached through `projectSection` (README) and `renderProjectFile` (project files). Covered.
   - `openMembers`, `childProjects` and `openBeams` already left done entries out. Covered.
   - Tests:
     - `render_test.go`: no test name or status in it pins a Done table. Covered.
     - `view_test.go`: updated. Covered.
     - `beammodes_test.go`, `TestRenderToDisk_ReadsTheInstalledBeamModes`: its done beam is checked through the reader's argument, not the README. Covered.
     - `beammodes_test.go`, `TestRenderToDisk_ShowsTheAccounts`: its done-project case read the Done row. **Not covered, finding 1.**
   - Docs and comments:
     - `docs/overview.md:556`, `doc.go:197-199` and `Render`'s comment: updated. Covered.
     - `RenderOrder`'s comment: **not covered, finding 2.**
     - `internal/boardcli/cli.go:1057` ("README order") and `store.go:712` ("agree with the rendered board"): they speak of order, which still holds for the open entries. No finding.
   - Skills, stencils and contracts: the search found no text describing a Done section or done rows in the markdown files. Covered.
2. `doneHeading` moves to `view.go`.
   - Its remaining uses, `sectionOf` and `sectionsOccupiedBy`, are both there. Covered.
   - The hub view has its own `doneSection` (`boardpanel.go:36`), and the projection still emits `Done`. Covered.
   - `docs/hub-view.md:300-302` describes the hub view's Done section, which stays. Covered.
3. `columnEntry` is removed. No use is left. Covered.
4. `beamSuffix` and `beamMarker` no longer serve a Done row. Both comments are updated, and the heading uses stay. Covered.
5. `render.go` shrinks to 1053 lines. The ratchet entry matches, as `PATTERN-file-length` asks. Covered.
6. Rule documents: my directive declares no PATTERN change, and the search found no entry describing the Done section. There is no `Pattern-Departure:` or `Loosened-Check:` trailer. Covered.

**Findings**

1. **LOW, consistency: `internal/boardengine/beammodes_test.go:72`**
   - Summary: the case `DonePlainProjectOwnAccountFieldIsNotShown` can no longer fail, because the README it reads has no row for a done project.
   - Evidence:
     - The case asserts that README.md lacks `` | `F` | ``, the own account of the done project `done-group` (line 34).
     - Before the diff, that project had a Done row whose Account cell came from `accountCell` (`render.go:641`), so the case guarded that cell.
     - Now `entrySections` (`render.go:654`) drops the row, and the test reads no project file.
     - The doc comment at line 22 still presents a done plain project as a case where the README or `board.html` shows no account.
   - Fix: remove the case, its `done-group` fixture entry, the unused `done` variable and the "done plain project" words in the comment.

2. **NIT, consistency: `internal/boardengine/layer.go:198`**
   - Summary: `RenderOrder`'s doc comment still says it "returns tasks in README order", with "then done entries" last, though the README now lists none.
   - Evidence: `layer.go:198-202` against `render.go:654`. The order itself is still right for `list`, `find` and the view projection.
   - Fix: call it the board's render order, and say that the README shows only its open entries.

**Tool calls**

1. `beammodes_test.go`, the two tests with done projects: my context held only grep lines of them.
2. `layer.go` header and `RenderOrder` comment, `store.go` near 712, `boardcli` list help, hubview's section constants and `docs/hub-view.md`: my context held only single-line hits or none.
3. A wider search of docs, contracts, plugins, patterns and Go for text that links the rendered files with done entries: the earlier searches used narrower wording.

I created no throwaway repository.
