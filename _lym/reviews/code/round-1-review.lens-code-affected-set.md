```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set lens. I traced what the diff's changes force outside the lines it touches.

**List: per change, the set found**
1. `projectBodyLines` renamed to `shiftedBodyLines(body, top)`: both the sole caller (`fileHeader`) and the new caller (`sectionLines`) pass the level. No old name is left in internal, docs, pattern, contracts or cmd. Covered.
2. `sectionSpan` extracted from `setBodySection`: its callers are `setBodySection`, `goalViewOf` and `besides`. The fenced-line rule moved with it into the doc comment. PATTERN-sole-parsers still holds, since it stays in `internal/boardengine`. Covered.
3. `BriefTask.GoalMark` / `goal_mark`: it is read by `RenderCompact`, which serves both `list --text` and `find --text`. Both JSON envelopes carry it.
   - The help of `list`, `boardcli/doc.go` and the `RenderCompact` doc are updated.
   - `find`'s help defers to the listing in general terms and stays true.
   - The existing `--text` assertions in `verbs_test.go` use projects with no goal, so they are unaffected.
   - Covered, apart from the step comment in F2.
4. `ViewProject.Goal` / `goal` in `board-data.js`: the readers are `board.html` and `boardpanel.go`.
   - The whole-struct comparison in `view_test.go:176` has no goal project, so nil holds.
   - The `boardengine/doc.go` projection text is updated.
   - Covered.
5. Project headings in the README and project files: the exact-heading tests (`action_test.go:367`, `view_test.go:166`, `render_test.go:367`) use projects with no goal. `docs/overview.md` and `boardengine/doc.go` are updated. Covered.
6. Project file order, with the goal block now above the render line: `renderedLine`'s wording is not covered, see F1.
7. Hub view heading, goal block and done row: `docs/hub-view.md` (table and Board section), the CSS and the `boardTestHub` comment are updated. The `hubview/doc.go` text about the panel stays true. The done row's altered title does not reach an edit form, since `rowActions` handles `KindProject` rows separately and forms read `view.Entries`. Covered.
8. `contracts/specs/board-policy-goal-spec.md` and other stencils: their statements about `lym board goal` stay true. No stencil is changed. Covered.
9. PATTERN: no changes are declared and no entry is made stale. `render.go` stays under the 1000-line cap. Covered.
10. Commit message: a single subject line, with no agreement claim, trailer or departure. Nothing to flag.

**Findings**

- **A1. LOW, consistency**, `internal/boardengine/render.go#renderedLine`
  - Summary: the project file now puts hours used above the line that dates it, and that line covers only what stands below it.
  - Evidence: `render.go:487` renders "every age below is as of then". `fileHeader` (`render.go:496-497`) puts `goal.pageLines()`, which ends in the "Used of the budget: N of M hours" line (`goalview.go`, `goalUsedText`), before `renderedLine()`. The mark can also hold an hours figure. The record says the page shows the hours "as of its render time, which the page already states".
  - Fix: reword the line so it covers the whole page, for example "every age and hour count on this page is as of then". First search the tests for the old wording; I did not check whether one asserts it.

- **A2. NIT, consistency**, `internal/boardengine/goal_test.go:1` and `internal/boardcli/verbs_test.go#stepProjectGoal`
  - Summary: two test comments no longer say what their tests cover.
  - Evidence: the `goal_test.go` header lists the form, who may change it and the counted starts, but `TestParseGoal` now also asserts the rendered README and project file (`goal_test.go:74-88`). The `stepProjectGoal` comment lists approve, read back and withdraw, but the step now also asserts the mark in `list --text` (`verbs_test.go:668`). The sibling header in `goalevaluation_test.go:2` was updated for the same reason.
  - Fix: add "and how the board files show it" to the `goal_test.go` header, and "marked in the text listing" to the step comment.

**Tool calls**
1. Searched for the old function name, `hubview/doc.go`, `find` help, and readers of `goal_mark` and `GOAL:`. My context lacked the package doc and a repository-wide reader search.
2. Searched docs, contracts and pattern for `board.html` and project-file descriptions, plus test users of the text listing and `ViewProject`. These were not in context.
3. Searched for other consumers of the brief list outside `boardcli`, the render-test headings and the commit body. The outside consumers were not in context.

No throwaway repository was created.
