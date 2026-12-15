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
