## Batch 01-board-view-fields, attempt 1

Card 1: ViewEntry and ViewProject carry the new keys; ParentBeam is set in buildView over the rendered tasks, not in viewEntry.
render.go is 1066 lines and its ratchet entry in cmd/lym/filelength_test.go says so.
Card 10: costdays.go holds CostDay, CostDayModel, UnpricedSession, costDays, liveRun and liveRuns.
CostDay.UnpricedSessions is an int count; CostReport.Unpriced lists the sessions.
readRunUsage is split: readUsageFiles reads a usage directory at a ref, and usageDirectory names its path.
A live run always yields one liveRun per slug; only a decoding failure adds a finding.
The gate runs a cold fixer for lint-comments findings; it edited doc.go in both packages and costdays.go.

signature change: plan:internal/reportengine#liveRuns: func liveRuns(src Sources, live []string) ([]liveRun, []Finding, error) -> func liveRuns(src Sources, live []string) ([]liveRun, []Finding, error) (unchanged signature; it returns one liveRun per slug of live, in order, with empty usage for a slug without a branch or run record)

Reads:
- `internal/boardengine/view.go`: the view projection types, buildView, viewProjects, viewEntry, sectionOf
- `internal/boardengine/view_test.go` lines 37-262: viewFixture and TestRenderBoardData
- `internal/reportengine/cost.go`: CostOptions, CostReport, ComputeCost, readRunUsage, readUsageFiles
- `internal/reportengine/cost_test.go`: usage-file helpers, TestComputeCost, TestComputeCostByDayAndModel

## Batch 02-hub-board-config, attempt 1

internal/hubboard holds Config plus the moved layoutseams.go and foreignhub.go; boardcli's pre-run calls hubboard.Config.
cli.go is now 1515 lines and its ratchet entry says so.
Config applies ApplySkipEnv and sets no strand name; callers set it.

Reads:
- `internal/boardcli/cli.go` lines 153-206: PersistentPreRunE, where the config load and seam calls were replaced

## Batch 03-board-panel, attempt 1

Card 3: the Board panel, its file route and layout live in internal/hubview/boardpanel.go and templates/board.html.
Hub.OpenBoard is set by viewcli's boardOf (internal/viewcli/board.go) in listHubs and readHub.
panelLink and linkPanel are the shared way to swap one panel alone; cards 4, 12 and 13 can reuse them.
The template parser of the toolchain refuses {{with}}..{{else if}}, so nest an {{if}} in the {{else}}.
The Board layout is the third shipped layout, after Now and Runs.

Reads:
- `internal/hubview/pages.go`: filterURL, layoutPageURL, servePanel and the frame's tile URL that linkPanel mirrors
- `internal/hubview/runspanel.go`: runsPageURL, hasRunsLayout and parseStamp, which the Board panel's run link and ages use
- `internal/hubview/runrecords.go` lines 60-72, 148-199: recordPage and serveRecord, the model for serveBoardFile
- `internal/boardserve/server.go` lines 258-295: namesFile and the file route the Board panel's route carries over
- `internal/testkit/boardkit/boardkit.go`: HubWithBoardConfig and WriteBoard, which build a real board in a temp hub for a tier0 test

## Batch 04-board-writes, attempt 1

Card 4: board writes live in internal/hubview/boardwrite.go (route, ops, field rules, answers) and boardforms.go (forms, row actions).
boardAnswer rides on PanelRequest.board; the Board panel draws a write's answer through the same Render.
A form posts a hidden board-form field naming itself; a button posts none, so its refusal lands on its row.
Forms and buttons carry data-page-query, so view.js rebuilds their query from the page as it does for a panel's refresh.
New shared test kit internal/testkit/formkit parses a page's forms the way a browser posts them; both new tests use it.
A new entry's type opens on the first type that is no sketch, since a sketch type with no recipe is refused.
Shortnames in a hubforge hub must be short: "brd" works where "boarded" is refused.
boardpanel.go is 760 lines; boardforms.go and boardwrite.go hold the write logic, so cards 6 and 12 can add beside them.

Reads:
- `internal/boardserve/write.go`: the rules the panel's writes carry over: staleView, staleEntry, entryOf, joinWarnings, promote, setStatus
- `internal/hubview/server.go` lines 88-152: Server fields, NewServer and the route table
- `internal/hubview/pages.go` lines 371-418: servePanel, the query and size check that panelRequest and refuseSmallPanel now share
- `internal/hubview/lifecycle.go`: begin and check, which hold a board write against a closing server
- `internal/viewcli/actions_linux_integration_test.go` lines 55-137: startBuiltServer and postAction, which the tier1 board test reuses

## Batch 05-open-at-a-layout, attempt 1

Card 5: WriteLauncher takes a layout segment and adds &layout=<segment>; serveAuth sends the page to layoutPageURL when the query names one.
refuseLayout is now refuseLayout(w, hub, dev *devFiles); layoutsSource(dev) in pages.go names the layouts' source and how to change it, and loadLayouts uses it too.
viewcli.Open(ctx, layout, devDir) is the body of `lym view open` after its refusals; openDeps has Layout.
Card 11: internal/reportengine/costruns.go holds RunCost, RunCostRow, runCostOf, runCostRows, newestFirst and liveRunCosts.
CostReport has Runs (landed, newest first) and Live (live slugs with no archive tag in the window, known cost descending).
A live slug is left out of Live when any named archive tag of the window carries its slug, landed or not.
The gate runs a cold fixer for lint-comments findings; it rewrote doc comments in both cards' files.

Reads:
- `internal/hubview/pages.go` lines 196-240: loadLayouts, refuseLayout and layoutsSource, the layouts' source and the layout refusal
- `internal/hubview/state.go` lines 139-165: WriteLauncher, which builds the /auth address
- `internal/viewcli/open.go` lines 52-125: openCommand, Open, openDeps and resolveOpenDeps
- `internal/reportengine/cost.go` lines 135-235: ComputeCost, which now fills Runs and Live
- `internal/reportengine/costruns.go`: the per-run cost rows and their order
- `internal/reportengine/cost_test.go` lines 383-540: sessionRecordText and TestComputeCostPerRun, over the in-memory world

## Batch 06-retire-board-server, attempt 1

Card 6 is committed in two commits: 68943b6b9 holds only the removals and the git mv, because a failed git add left the edits unstaged; af739aa1b holds the rest as the (fix) commit.
lym board open now calls viewcli.Open(ctx, "board", "") and boardcli imports viewcli; the board layout segment is boardLayoutSegment in serveopen.go.
cli.go is 1514 lines and its ratchet entry says so.
The card gate's only failure is "./internal/boardserve: directory not found", the card's own deleted package; tier0 (1762 passed), tier1 (2084 passed), vet and guard tier0 all pass otherwise.
The three cmd/lym guard tests the gate skips (daemon wakeups, file length, removed verbs) were run apart and pass.
An unknown board subcommand is refused as `unknown command "serve" for "board"`, and the test row asserts that text.
The gate's cold fixer edited serveopen.go (comment lines) and serveopen_test.go (the unknown-command fragment) before the commits.

Reads:
- `internal/boardcli/serveopen.go`: the old serve and open verbs, the open sequence and the detached spawn, all replaced by one openCommand
- `internal/viewcli/open.go` lines 52-125: openCommand, Open(ctx, layout, devDir) and openDeps, which lym board open now calls
- `internal/boardengine/view.go` lines 1-20: the header comment and imports that BoardRevision's removal changed

## Batch 06-retire-board-server, attempt 2

Card 6 stays committed as 68943b6b9 and af739aa1b (fix); this attempt added no commit.
The verify gate again fails only on "./internal/boardserve: directory not found", with no recorded card touching it.
Tier0, tier1, vet and guard tier0 pass otherwise.

## Batch 06-retire-board-server, attempt 3

Card 6 stays committed as 68943b6b9 and af739aa1b (fix); this attempt added no commit.
The card gate now passes: tier0 (1856 passed), tier1 (95 passed), vet and guard tier0, with no boardserve failure.
The three cmd/lym guard tests the gate skips (daemon wakeups, file length, removed verbs) were run apart in attempt 1 and passed.

Reads:
- `internal/boardcli/serveopen.go`: the single openCommand that calls viewcli.Open with the board layout segment

## Batch 07-board-html-file-mode, attempt 1

Card 7: board.html is rewritten whole to file mode (no live switch, requests, forms or write styles); view.go's header already named the Board panel, so it needed no edit.
RoleBoardServer's comment is in internal/runproc/record.go and doc.go says the same.
Card 8: three git mv renames in internal/boardcli, each header's file name changed; nothing else referenced the old names outside docs/research.
Card 9: cmd/lym/browserserver_test.go scans net/http server names by AST (SharedMode) under internal, cmd and tools; internal/hubview holds the only use (run.go).
PATTERN.md is 15561 bytes, under the 15564 line.
The batch gate passed: tier0, tier1, vet and guard tier0.

Reads:
- `internal/boardengine/board.html`: the whole page script and styles, cut to file mode
- `internal/runproc/record.go` lines 28-75: the Role constants, RoleBoardServer and RoleAdopt comments
- `cmd/lym/ghguard_test.go`: the model of a scankit guard test with allowlist, floor and markers
- `internal/testkit/scankit/scankit.go` lines 30-186: SharedMode, Options, File.AST and Walk

## Batch 12-cost-day-and-live-panels, attempt 1

Card 12: internal/hubview/cost.go holds CostFacts and its types, costWindow, readCosts, drawDays and both panels; templates costdaily.html and costlive.html.
Hub.ReadCosts is nil for a hub whose costs are not read; HubRun.LiveSession is set by viewcli's readAsking, which now also returns whether a session lives.
internal/viewcli/costs.go holds costCache (nil receiver of `of` gives a nil reader), computeCosts and costFactsOf.
listHubs and readHub take a *costCache; serveOptions makes the one cache of the server.
The Cost layout is the fourth shipped layout, after Now, Runs and Board.
Cost selections are the page's query: cost-days, cost-day and cost-unknown (engine/model).
The gate runs a cold fixer for lint-comments findings; it split comment lines in cost.go, costs.go and viewcli/doc.go.
A template's {{if}}..{{else if}} parses; only {{with}}..{{else if}} is refused.

Reads:
- `internal/reportengine/costdays.go`: CostDay, CostDayModel, UnpricedSession and liveRuns, which the cost facts map from
- `internal/reportengine/costruns.go`: RunCost, whose KnownUSD feeds the live panel
- `internal/viewcli/runs.go` lines 331-357: readAsking, which reads the session states of a worktree
- `internal/viewcli/hubs.go` lines 18-70: listHubs and readHub, where each hub's readers are set
- `internal/hubview/runspanel.go` lines 88-211: runsLink and the run list's chips, which the daily panel's chips reuse
- `internal/viewcli/runpanels_test.go`: the tier1 test that now writes usage records and drives the cost panels

## Batch 13-cost-run-panels, attempt 1

Card 13: internal/hubview/costruns.go holds LandedCost, RowCost, SessionCost, both panels, per100Lines, sortRunCosts and the median; templates costlanded.html and costrun.html.
CostFacts.Landed is filled by viewcli's landedCostOf (internal/viewcli/costs.go); LandedCost.Lines is nil unless the run's landed-size record exists, so per100Lines needs a known cost and a size above zero.
Cost selections are the page's query: cost-recipe, cost-sort, cost-run (an archive tag) and cost-row; a row with no name is opened as "(no row)".
The Cost layout now has four tiles; cost-landed is 7x3 at 0,3 and cost-run 5x3 at 7,3.
TestRunPanels_ShowARunsRowsAndRecords tags the usage commit with fabriclayout.ArchiveTagName, so the run is landed and cost-live shows "No run is live." instead of its bar.
A hub whose layouts hold Runs renders the run name as a link, so tier1 expects the link form.
The gate runs a cold fixer; it adjusted two test expectations (hx- attributes on the clear-day link, the run link) and split comment lines in costruns.go.

Reads:
- `internal/hubview/cost.go`: CostFacts, costWindow, readCosts, formatUSD, countSessions, and the daily and live panels the new panels sit beside
- `internal/hubview/cost_test.go`: costTestFacts, costTestHub, renderCost, TestCostPanels and now TestCostRunPanels with costTestLanded
- `internal/hubview/costruns.go`: the landed and run panels, their facts and helpers
- `internal/viewcli/costs.go` lines 131-200: costFactsOf, landedCostOf and stampOf, which map the report to the panels' facts
- `internal/viewcli/runpanels_test.go`: the tier1 test that writes usage records, tags the commit and drives every cost panel

## Batch 14-spec-and-study, attempt 1

Card 14 is docs only: spec.md (Farm, Board, Cost), the study's preamble outcome, its README entry and overview.md.
The study's outcome names hub-view-frame, hub-view-now, hub-view-actions, hub-view-runs (Lym-Landing trailers) and hub-view-board-cost.
The card gate ran no tier0 tests (empty scope) and passed the guard tests, which include the research preamble guard.

Reads:
- `docs/design/gui/spec.md`: the Farm, Board and Cost sections the card edits
- `docs/research/README.md` lines 11-40, 57-58: the preamble rules and the study's index entry
- `docs/overview.md` lines 428-431, 602-607: the internal/hubview line and the view passage
