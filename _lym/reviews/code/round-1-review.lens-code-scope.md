```yaml
lens: code-scope
outcome: reported
```

Code-scope lens: tracing each change in `87eb956..HEAD` to a goal point of the board entry. The decision record has no `Added after Discussion` entries.

**Per change, the decision it traces to**
- C1, the markdown renderer (`internal/hubview/markdown.go`, `markdown_test.go`, the goldmark lines in `go.mod` and `go.sum`), traces to goal G1: D13, goldmark as a new dependency, no raw HTML, one renderer in hubview.
- C2, the run list (`runspanel.go`'s `runsPanel`, `templates/runs.html`, the picker and table CSS), traces to G2, D14 R1, with the selected run as a URL parameter.
- C3, the strip and rows (`runrows.go`, `templates/runrows.html`, the `.box` and `at-&lt;state&gt;` CSS, and `reachedRows` and `runStrip` in `runspanel.go`), traces to G2: R2 and R3.
- C4, the halts panel (`runhalts.go`, `templates/runhalts.html`), traces to G2: R4.
- C5, the records panel and record page traces to G3: R5. It covers `runrecords.go`, `templates/runrecords.html`, `templates/record.html`, the `/r/{slug}/{record...}` route in `server.go`, the `pages.go` embed, `Hub.ReadRecords` in `hub.go`, `viewcli/records.go`, and the `ReadRecords` wiring in `viewcli/hubs.go`.
- C6, the run actions in `actions.go` (`run-pause`, `run-resume`, `run-goto`, `run-decision` and `run-cancel`, `checkRunAction`, `pauseArgs`, `runActionKey`), traces to G4: R8 through D9's table.
  - The sketch `docs/design/gui/02-runs.svg` draws `resume`, so `run-resume` is in scope.
  - Extracting `actionDir` and `worktreeAbsentRefusal` and sharing the verb slices is forced by C6.
- C7, the links (`hubspanel.go` `stateCount.URL`, `header.html`, `inbox.go` `RunURL`, `inbox.html`, `runsPageURL`), traces to G5: H1, A4 and A6.
- C8, the Runs layout in `viewconfig/template.yaml`, traces to G6, the view template gaining the Runs layout. The `layout_test.go` edits are forced by C8 and by the new panel names.
- C9, `viewcli/runs.go` (`Recipe`, `Beam`, `History` and `ResumeRefusal` on `HubRun`; `readRows` becoming `readRecipe`, read for every run whose task worktree is here), is forced by C2, C3 and C6 for R1's recipe and beam, R2 and R3's history, and R8's resume refusal.
- C10, `panel.go`'s registry and `doc.go`, is forced by C2 to C5.
- C11, `docs/hub-view.md`, traces to the Goal's Delivers line, "docs/hub-view.md's Runs lines".
- No change traces to no goal point.
- `internal/viewcli` is missing from the record's `## Scope` list, but that section is the writer's own claim and not the measuring stick, so this is no finding.

**Per decision, the changes that build it**
- G1, D13: C1.
- G2, D14's R1 to R5 and R8 at the spec's sizes: C2, C3, C4, C5, C6 and C9.
  - The smallest sizes match the spec table: 6×2, 6×3, 4×2 and 3×2.
  - R8 is built only in part; see F1.
- G3, R5 through D13's renderer, with records not reached greyed: C5.
- G4, R8 through D9's table: C6.
- G5, H1, A4 and A6 links: C7.
- G6, the view template gains Runs: C8.
- Delivers, the docs: C11.

**Findings**

F1
- severity: MEDIUM
- class: scope
- location: `internal/hubview/templates/runrows.html` (the `run-actions` define) and `internal/hubview/runrows.go` `runActions`
- summary: R8's rule that a verb the run's state refuses gets a disabled button, with the refusal as its tooltip, is built for `resume` alone.
  - `pause`, `goto`, `decision` and `cancel` are disabled only for a missing task worktree, a run another machine owns, or a busy action. They are never disabled for the run's state.
  - The goto verb's own help says it "refuses a running run" and "moves a run only back, to a row at or before its current row". The panel still offers `goto` to any later row on a running run.
  - `cancel` stays enabled on a `cancelling` run.
- evidence:
  - `docs/design/gui/spec.md`, R8: "A button whose verb the run's state refuses is disabled, with the refusal as its tooltip."
  - `internal/loomcli/cli.go`, Goto Long text, lines ~525–535.
  - `runActionsView` carries only `Refusal`, `ResumeRefusal` and `RowsRefusal` (diff 003, `runrows.go` lines ~853–864).

No throwaway repositories created.

Tool calls:
1. Grepped `docs/design/gui/02-runs.svg` for the action labels and `static/view.css` for the strip box classes. My context lacked the sketch's buttons, needed to decide whether `resume` is in R8's scope, and the CSS past line 60 of the static diff, needed to confirm R2's state colours.
