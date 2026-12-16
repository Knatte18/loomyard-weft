```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the committed diff. I ran each changed function and branch by hand on concrete inputs. I ran no tests, since a fork may not start gate runs.

**List: function or branch, case, result**

| Function or branch | Case | Result |
|---|---|---|
| `entrySections`, new `!isDone` filter (`render.go:652-657`) | Root of `viewFixture`: T7 and P3 are done and dropped. The open tasks and notes go to their sections, and open projects match neither kind filter. | Correct |
| `entrySections`, no entries | Every member is done, or there are none: `own` is nil, the layer loop never runs, and `section` returns early for each empty list. It returns nil lines. | Correct |
| `entrySections`, `KindTask` filter without its own done check | Done task T11 in gamma is already gone from `own`; T10 stays, under Ready. | Correct |
| `entrySections`, layer-run loop | `own` keeps the order of `b.ordered`, and dropping done entries splits no contiguous layer run. | Correct |
| `entrySections`, `KindNote` filter without its own done check | A done note is gone from `own`. A type left with no notes gives `noteTable(nil)`, which returns a table, and `section` drops it. | Correct |
| `projectBody`, through `entrySections` (`render.go:614`) | A project with an open sub-project whose own entries are all done: `own` is empty, so no bare `Own entries` heading renders. | Correct |
| `projectSection` and `openMembers` | An open project whose members are all done renders its heading with `(0)`, its facts and no table. The count already left done entries out. | Correct |
| `childProjects` (unchanged, now the only listing of sub-projects) | Delta, open under done gamma, is listed under the root and in gamma's own file. Epsilon, done under gamma, is listed in neither. | Correct |
| `renderFiles` over done projects | `project-gamma.md` still renders, so delta's up link resolves. | Correct |
| `doneHeading` moved to `view.go`; `columnEntry` removed | `sectionOf` gives Done for T7 and T11, and `sectionsOccupiedBy` puts Done last. My search outside `render.go` and `view.go` found no other use of either name. | Correct |
| `beamSuffix` | Its one remaining use pair is headings. A non-beam gives an empty suffix. | Correct |
| New subtest `MarkdownBoardFilesListNoDoneEntry` | The old render matched T7 and P3 in the root tables, and T11 and P5 in gamma's. The heading `# P3 Gamma` does not match the needle `\| P3 \|`, and T10 and P4 match as asserted. | Correct |
| Error paths | The diff adds and changes none. `renderFiles` still returns the errors of `RenderOrder`, `buildView` and `boardDataScript` before anything is written. | Correct |

**Findings**

None.

**Outside my lens**

An open task directly in a done project, such as T10, no longer has a path from `README.md`, because the Done row was the link to that project's file. The change description states this, and the goal's "a done project gets no row anywhere" causes it.

**Tool calls**

None. I created no throwaway repository.
