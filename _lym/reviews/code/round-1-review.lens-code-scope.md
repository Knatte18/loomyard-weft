```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points that ask for it (lens code-scope).

**Decisions** (the decision record alone is the answer key; it has no `Added after Discussion` entry)
- G1: the README and each project file render no `Done` section and no done entry.
- G2: a done project gets no row anywhere, and an open project under a done one stays under the root.
- G3: `list`, `get`, `find` and `prune` stay as they are; only the rendered files change.
- G4: update the docs and tests that describe or pin the `Done` section.

**Per change**

| Change | Traces to |
|---|---|
| `render.go` `entrySections`: filters done entries when it collects `own`, and drops the `Done` table with its done-project row | G1, G2 |
| `render.go`: removes `columnEntry` and the per-kind `!isDone` checks | forced by the `entrySections` change, which leaves them unused or redundant |
| `render.go`: comments on `Render`, `beamMarker`, `beamSuffix`, `entrySections` | forced; the old text named the Done row |
| `view.go`: `doneHeading` moves here | forced; its only remaining users are `sectionOf` and `sectionsOccupiedBy` |
| `view.go`: comments on `BoardView`, `ViewProject.Parent`, `ViewEntry.Section`, `viewProjects`, `sectionOf`, `sectionsOccupiedBy` | forced; the old text called Done a README section |
| `doc.go`: three README lines | G4 |
| `docs/overview.md`: one line | G4 |
| `view_test.go`: subtest `MarkdownBoardFilesListNoDoneEntry` and its doc line | G4, pinning G1 and G2 |
| `view_test.go`: `viewFixture` comment | forced; the README no longer shows every section |
| `filelength_test.go`: ratchet 1066 to 1053 | forced by `PATTERN-file-length`; `render.go` has 1053 lines |

No change traces to none.

**Per decision**
- G1: built by the `entrySections` change. Both `renderReadme` and `renderProjectFile` reach entries only through it and `childProjects`, which already skips done projects.
- G2: built by the same change. The open-project half needed no code, since `childProjects` (`render.go:731-739`) already places such a project under the root, and the new subtest pins it.
- G3: holds with no change. The diff touches no command or store code.
- G4: built by the `doc.go`, `docs/overview.md` and `view_test.go` changes.

**Judged, not a finding**
- `board-data.js` and `board.html` keep their Done section. G1 names only the README and the project files, and I read G2's "no row anywhere" within that subject. `_lym/landing/summary.md` states this choice openly.
- `README.md` no longer leads to an open task or note directly in a done project. That follows from G2's "no row anywhere", and the change description says so.

**Findings:** none.

**Tool calls:** none made, and no throwaway repository created.
