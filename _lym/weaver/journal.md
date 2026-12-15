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
