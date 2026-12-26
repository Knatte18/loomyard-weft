```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff to the goal points of the decision record.

**Decisions** (the record's `## Goal` is the board entry; there are no `Added after Discussion` entries)
- **G1, the mark:** every place that shows a project carries a mark for a goal project, saying where the goal stands. The places are the front page, the project's page, `list --text` and the hub view.
- **G2, the goal:** its text stands right below the heading, labelled, on the front page, the project's page and the hub view. The project's page shows it once, and the list shows the mark alone.
- **G3, the progress:** the project's page and the hub view show the counts, each check's latest answer and the budget used. They say so when no check has been tried. The front page has one line of counts.
- **G4, the source:** everything comes from what `lym board goal` reads, with no new stored field.
- **G5, an unreadable form:** it shows the mark and the fault, and never stops the render.
- **G6, no goal:** such a project shows as it does today.
- **G7, the hours:** they are as of the render time, "which the page already states".

**Changes, and the decision each traces to**

| Change | Traces to |
|---|---|
| `goalview.go`: `GoalView`, `goalViewOf`, `goalStateText` | G1, G4, G5, G6 |
| `goalview.go`: progress, check and used texts | G3, G7 |
| `goalview.go`: `sectionLines`, `pageLines`, `closedFence` | G2, G3 |
| `goalview.go`: `besides`; `sectionSpan` split out of `setBodySection` | G2 (shown once); the split is forced |
| `render.go`: `fileHeader`, `projectSection` | G1, G2, G3 |
| `renderbody.go`: `projectBodyLines` becomes `shiftedBodyLines` with a level | forced by G2 |
| `brieftask.go` `goal_mark`, `text.go` | G1; the JSON key is computed, not stored, so G4 holds. `find --text` follows through the shared renderer |
| `view.go` `ViewProject.Goal` | forced by the hub view (G1 to G3) |
| `boardpanel.go`, `templates/board.html`, `view.css` | G1, G2, G3, G5 |
| `boardengine/board.html` | G1, G2, by "Every place that shows a project to the operator"; the entry does not name this page, so the missing check list is no gap |
| Docs, package docs, CLI help | forced by the traced changes |
| Test edits in four files | forced by the traced changes |

No change is without a decision.

**Decisions, and what builds each**
- G1: built on all four named surfaces, nested sections and the done rows of the hub view included.
- G2: built, except for a done project in the hub view (S2).
- G3: built, except for a done project in the hub view (S2).
- G4: built. Nothing is added to `board.json`.
- G5: built on every surface.
- G6: built. A project with neither the heading nor an approval gives a nil view, and every renderer then adds nothing. A project that uses `## Goal` for free text now shows a fault, which I read as G5 rather than a break of G6. This hub's board holds no project with that heading.
- G7: the hours are computed at render time, but the page's statement does not cover them (S1).

**Findings**

**S1. LOW, consistency.** Location: `internal/boardengine/render.go:487` (`renderedLine`)
- Summary: the project's page states its render time as "every age below is as of then", but the hours used now stand above that line and are no age, so the page does not say when they were read.
- Evidence: `render.go:496-497` puts `goal.pageLines()` before `b.renderedLine()`. `goalview.go:150` words the used line with no time. The record says "A rendered page shows the hours used as of its render time, which the page already states."
- Possible fix: word the line so that it covers the whole page, such as "every age and the hours used on this page are as of then".

**S2. LOW, scope.** Location: `internal/hubview/boardpanel.go:368` (`doneProjectEntry`)
- Summary: a done goal project shows only its mark in the hub view, even when its row is expanded, so its goal, checks and budget used are missing there.
- Evidence: `boardpanel.go:373-377` copies only the mark into the title and sets no `Body`, so `detail` (`boardpanel.go:440-472`) has nothing of the goal to show. The project's own file does show all of it, since `render.go:140-144` renders done projects too. The record asks for the goal, counts, checks and budget in the hub view with no exception for done projects.
- Against it: `docs/hub-view.md` states the narrower behaviour on purpose, and the row links to the design file, which holds the goal's text but not the answers. A handler could fairly accept the gap.

**Tool calls**
1. `lym board list-full` filtered for projects with a `## Goal` heading, and the help text of `find`. My context lacked whether any project here would change under G6, and whether `find` is a separate surface.

I created no throwaway repository.
