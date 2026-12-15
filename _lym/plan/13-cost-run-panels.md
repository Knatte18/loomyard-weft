# Card 13 — cost-run-panels

**Create:**
- `plan:internal/hubview#LandedCost` -> `type LandedCost struct`
- `plan:internal/hubview#RowCost` -> `type RowCost struct`
- `plan:internal/hubview#SessionCost` -> `type SessionCost struct`
- `plan:internal/hubview#costRecipeParam` -> `const costRecipeParam = "cost-recipe"`
- `plan:internal/hubview#costSortParam` -> `const costSortParam = "cost-sort"`
- `plan:internal/hubview#costRunParam` -> `const costRunParam = "cost-run"`
- `plan:internal/hubview#costRowParam` -> `const costRowParam = "cost-row"`
- `plan:internal/hubview#costLandedPanelName` -> `const costLandedPanelName = "cost-landed"`
- `plan:internal/hubview#costRunPanelName` -> `const costRunPanelName = "cost-run"`
- `plan:internal/hubview#costLandedPanel` -> `type costLandedPanel struct`
- `plan:internal/hubview#costLandedPanel.Smallest` -> `func (costLandedPanel) Smallest() Size`
- `plan:internal/hubview#costLandedPanel.Render` -> `func (costLandedPanel) Render(w io.Writer, request PanelRequest) error`
- `plan:internal/hubview#per100Lines` -> `func per100Lines(run LandedCost) (float64, bool)`
- `plan:internal/hubview#sortRunCosts` -> `func sortRunCosts(runs []LandedCost, key string)`
- `plan:internal/hubview#costRunPanel` -> `type costRunPanel struct`
- `plan:internal/hubview#costRunPanel.Smallest` -> `func (costRunPanel) Smallest() Size`
- `plan:internal/hubview#costRunPanel.Render` -> `func (costRunPanel) Render(w io.Writer, request PanelRequest) error`
- `internal/hubview/templates/costlanded.html`
- `internal/hubview/templates/costrun.html`
- `plan:internal/hubview#TestCostRunPanels` -> `func TestCostRunPanels(t *testing.T)`

**Edit:**
- `plan:internal/hubview#CostFacts`
- `plan:internal/viewcli#costFactsOf`
- `internal/hubview#panels`
- `internal/hubview#TestValidateLayouts`
- `internal/viewcli#TestRunPanels_ShowARunsRowsAndRecords`
- `internal/viewconfig/template.yaml`
- `docs/hub-view.md`

**Extends:**
- `internal/hubview/doc.go`
- `internal/hubview/static/view.css`

**Uses:**
- `internal/viewcli/doc.go`
- `internal/hubview#runsPageURL`
- `internal/hubview#hasRunsLayout`
- `internal/hubview#clockFormat`
- `internal/shedrun#WriteLandedSize`
- `internal/fabriclayout#ArchiveTagPrefix`

**After:**
- `12-cost-day-and-live-panels`

**Intent:** Add the panels `cost-landed` (C1) and `cost-run` (C2), which complete the Cost layout.

`CostFacts` gains `Landed []LandedCost`, which `costFactsOf` fills from the report's landed runs, newest first.
A `LandedCost` holds the run's slug, archive tag, recipe, profile and landing time, its dollars, known dollars, hours and lines,
its count of sessions of unknown cost, and its `Rows`.
A `RowCost` holds a row's name, known dollars, four token sums and its sessions, and a `SessionCost` one session's role, model, counts, dollars and span.
An unknown figure stays nil, never zero.

**`cost-landed`**, smallest 5×2.
A table of the window's landed runs, newest first: run, recipe and profile, landed, cost, active hours, lines and dollars per 100 changed lines.
Each head sorts through `cost-sort`, a recipe picker filters through `cost-recipe`, and `cost-day` keeps the runs landed on that UTC day, with a link that clears it.
The title gives the count and the sum of the known costs.
`per100Lines` gives a figure only for a run with a known cost and a landed size above zero.
One above 1.5 times the median of the window's figures, taken before the filters, has the class the stylesheet draws bold orange.
A cost with an unknown session shows as its known sum with a `+`, and one with no known session as a dash.
A line sets `cost-run` to the run's archive tag, since a slug can land more than once.
A tile narrower than seven columns or lower than three rows leaves out recipe and lines and folds the picker away.

**`cost-run`**, smallest 4×2.
It shows the run `cost-run` names: its known cost, session count, active hours, lines and the sessions of unknown cost.
One line per row of its `Rows`, with an SVG bar split into input, output, cache write and cache read, each part with a `<title>` of its count.
The bar's length is the row's share of the run's highest row cost.
`cost-row` opens one row's sessions, with role, model, the four counts, cost and the time from start to end.
The sketch asks for a session's active time, which no usage record holds: a `SessionUsageRecord` has a start and an end alone.
The title links to the run through `runsPageURL` where `hasRunsLayout` holds.
With no run picked it asks to pick one in the landed runs, and for a tag outside the window it says so and names the window chips.
A tile narrower than five columns or lower than three rows leaves out the token split and the session rows.

`template.yaml`'s `Cost` layout gains `cost-landed` 7×3 at 0,3 and `cost-run` 5×3 at 7,3.
`docs/hub-view.md` gets the two rows and the parameters, and says that a session's time is its span from start to end.

`TestCostRunPanels` is `tier0` and goes in the file of `TestCostPanels`, handing in a `CostFacts` value the same way.
Its rows check the default and a picked sort, the recipe and the day filter, the mark over 1.5 times the median,
an unknown cost's `+`, the split's titles, an opened row, the two notices and what the smallest tiles drop.
`TestValidateLayouts` expects the two names.
It adds about 0.1 seconds to a `tier0` run.

`TestRunPanels_ShowARunsRowsAndRecords`, `tier1`, also writes a landed-size record before its commit of the usage files,
and gives that commit an archive tag of the run's slug before the first read of a cost panel, since the cache keeps the first answer.
It then checks that `cost-landed` shows the run with its known dollars and a `+`, and that `cost-run` shows its row for that tag.

**ImpactSummary:** Two new panels over the reader that stands; no existing panel changes.
