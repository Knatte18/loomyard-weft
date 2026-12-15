# Card 12 — cost-day-and-live-panels

**Create:**
- `plan:internal/hubview#CostFacts` -> `type CostFacts struct`
- `plan:internal/hubview#CostDay` -> `type CostDay struct`
- `plan:internal/hubview#ModelCost` -> `type ModelCost struct`
- `plan:internal/hubview#UnknownCost` -> `type UnknownCost struct`
- `plan:internal/hubview#LiveCost` -> `type LiveCost struct`
- `plan:internal/hubview#costDaysParam` -> `const costDaysParam = "cost-days"`
- `plan:internal/hubview#costDayParam` -> `const costDayParam = "cost-day"`
- `plan:internal/hubview#costUnknownParam` -> `const costUnknownParam = "cost-unknown"`
- `plan:internal/hubview#costDailyPanelName` -> `const costDailyPanelName = "cost-daily"`
- `plan:internal/hubview#costLivePanelName` -> `const costLivePanelName = "cost-live"`
- `plan:internal/hubview#costWindow` -> `func costWindow(request PanelRequest) (days int, since time.Time)`
- `plan:internal/hubview#readCosts` -> `func readCosts(request PanelRequest) (CostFacts, []HubRun, error)`
- `plan:internal/hubview#formatUSD` -> `func formatUSD(usd float64) string`
- `plan:internal/hubview#costDailyPanel` -> `type costDailyPanel struct`
- `plan:internal/hubview#costDailyPanel.Smallest` -> `func (costDailyPanel) Smallest() Size`
- `plan:internal/hubview#costDailyPanel.Render` -> `func (costDailyPanel) Render(w io.Writer, request PanelRequest) error`
- `plan:internal/hubview#dayChart` -> `type dayChart struct`
- `plan:internal/hubview#drawDays` -> `func drawDays(request PanelRequest, days []CostDay, window int, since time.Time) dayChart`
- `plan:internal/hubview#costLivePanel` -> `type costLivePanel struct`
- `plan:internal/hubview#costLivePanel.Smallest` -> `func (costLivePanel) Smallest() Size`
- `plan:internal/hubview#costLivePanel.Render` -> `func (costLivePanel) Render(w io.Writer, request PanelRequest) error`
- `plan:internal/viewcli#costKeep` -> `const costKeep = 2 * time.Minute`
- `plan:internal/viewcli#costErrorKeep` -> `const costErrorKeep = 15 * time.Second`
- `plan:internal/viewcli#costCache` -> `type costCache struct`
- `plan:internal/viewcli#newCostCache` -> `func newCostCache() *costCache`
- `plan:internal/viewcli#costCache.of` -> `func (c *costCache) of(prime *lymcwd.Location) func(since time.Time, live []string) (hubview.CostFacts, error)`
- `plan:internal/viewcli#computeCosts` -> `func computeCosts(prime *lymcwd.Location, since time.Time, live []string) (hubview.CostFacts, error)`
- `plan:internal/viewcli#costFactsOf` -> `func costFactsOf(report reportengine.CostReport, priced map[string]bool) hubview.CostFacts`
- `internal/hubview/templates/costdaily.html`
- `internal/hubview/templates/costlive.html`
- `internal/hubview/cost_test.go`

**Edit:**
- `internal/hubview#Hub`
- `internal/hubview#HubRun`
- `internal/hubview#panels`
- `internal/hubview#TestValidateLayouts`
- `internal/viewcli#listHubs` -> `func listHubs(stateDir string, handed []string, costs *costCache) []hubview.Hub`
- `internal/viewcli#readHub` -> `func readHub(path, shortname, stateDir string, costs *costCache) hubview.Hub`
- `internal/viewcli#readAsking` -> `func readAsking(worktree *lymcwd.Location, now time.Time) (asking []hubview.AskingSession, live bool)`
- `internal/viewcli#readRuns`
- `internal/viewcli#serveOptions`
- `internal/viewcli#TestListHubs`
- `internal/viewcli#TestRunPanels_ShowARunsRowsAndRecords`
- `internal/viewconfig/template.yaml`
- `docs/hub-view.md`
- `pattern/PATTERN-cli-cobra.md`

**Extends:**
- `internal/hubview/doc.go`
- `internal/viewcli/doc.go`
- `internal/hubview/static/view.css`

**Uses:**
- `internal/reportcli#PrimeGeometry`
- `internal/reportengine#Open`
- `internal/shuttleengine#ReadSessionStates`
- `internal/shuttleengines#RecordReaders`
- `internal/shedrun#WriteSessionUsage`
- `internal/shedrun#WriteRunUsage`

**After:**
- `3-board-panel`
- `11-cost-per-run`

**Intent:** Add the panels `cost-daily` (C3) and `cost-live` (C5 and C6), the reader they share, and the Cost layout.

**The reader.**
`Hub` gains `ReadCosts func(since time.Time, live []string) (CostFacts, error)`, nil for a hub whose costs are not read.
For a nil one `readCosts` returns an error saying that this hub's costs are not read here.
`CostFacts` and the types it holds are `hubview`'s own, so the engine does not import `reportengine`:

- `Days []CostDay`: a UTC date, its known dollars, a `ModelCost` per model, and its count of sessions of unknown cost.
- `Unknown []UnknownCost`: one per session of unknown cost, with run, row, role, engine, model, day and reason.
- `Undated`: the count of sessions with no day.
- `Live []LiveCost`: a live run's slug and known dollars.

`computeCosts` takes the geometry from `reportcli.PrimeGeometry`, opens the sources,
runs `reportengine.ComputeCost` with the live slugs and a minimum of one run, and reads which engines price messages from `shuttleengines.RecordReaders`.
`costFactsOf` maps the report; the reason is `no pricer` for an engine that prices nothing, and `not in the price table` for any other.

`reportengine.Open` asks origin for archive tags and may fetch, and the report walks the window's history.
A panel refreshes every 5 seconds, so `costCache` keeps each answer for `costKeep` per hub path and window start.
It keeps an error for `costErrorKeep` alone, so a short loss of the network does not blank the panels long after it ended.
Its lock per key makes the layout's panels wait for one computation, and while one runs the open panels keep what they show.
`serveOptions` makes the one cache of the server and hands it to each `listHubs`; a nil cache gives hubs with a nil `ReadCosts`, as the tests of other panels pass.

`costWindow` reads `cost-days`, one of 7, 14, 30 and 90 and 14 for any other value.
The window opens at midnight UTC that many days back, today included.
`readCosts` passes the slugs of the hub's runs in flight as the live ones, leaving out a run another machine owns, and returns the runs beside the facts.

`HubRun` gains `LiveSession`, which says that a session of the run still lives, so its cost is not yet recorded.
`readAsking` reads the session states already, and returns beside the asking ones whether any state is neither dead nor unknown; `readRuns` stores it.
`HubRun.Running` would not do: it also holds while a row runs no session, such as a gate.

**`cost-daily`**, smallest 4×2.
One stacked bar per day of the window, a day with no session an empty place, drawn as SVG by `drawDays` with each model a class.
Each mark has a `<title>` with the date, the total and the split.
Today's bar has a class that fades and outlines it.
A bar links to the page with `cost-day` set, and a click on the day already set clears it.
Chips pick the window, and the subtitle gives the sum and says that costs are API list prices.
The legend names the models, the count of sessions of unknown cost, which are never drawn, and the count of undated ones when there are any.
A tile narrower than eight columns or lower than three rows leaves out the totals over the bars and the legend.
Sizes and colours are SVG attributes and classes, since the server's policy admits no `style` attribute.

**`cost-live`**, smallest 3×2.
One line per live run, longest bar first, with its known cost; a dot marks a run whose `LiveSession` holds.
Each run's bar is SVG drawn in Go with a `<title>` holding the run and its known cost.
A run that already has its archive tag is not in `Live`, so a landing run shows no bar here.
Under them stand the window's sessions of unknown cost by engine and model, with their count and reason.
A line opens its sessions through `cost-unknown`, which holds the engine and model, and lists each with run, row, role and day.
A tile narrower than four columns or lower than three rows shows their count alone.

Costs that do not read show the error in the panel, with no chart, and say that they are read again within seconds and that `lym report cost` from the prime shows the same cause.

**Layout and docs.**
`template.yaml` gains the layout `Cost` with `cost-daily` 8×3 at 0,0 and `cost-live` 4×3 at 8,0.
`docs/hub-view.md` gets the panels' rows, a Costs passage with the window, the UTC days and how old a figure may be, and the layout.
`PATTERN-cli-cobra.md`'s bullet on `viewcli` gains `reportcli` and `reportengine`.

**Tests.**
`cost_test.go` is `tier0`, in package `hubview`.
`TestCostPanels` renders both panels from a `CostFacts` value handed through `Hub.ReadCosts`, as the runs panels' tests hand in runs.
Its rows check the bars' titles, the missing day, today's class, the unknown count, the link of a day, the window the reader was asked for,
the live order, dot and bar titles, the two reasons and the opened sessions, and what the smallest tiles drop.
It adds about 0.1 seconds to a `tier0` run.
`TestValidateLayouts` expects the segment `cost` and the two names.
`TestRunPanels_ShowARunsRowsAndRecords`, `tier1`, passes a cache and drives the real report.
It writes a run record and two session records, one of unknown cost, into its run's usage directory and commits them in the run's records worktree.
`cost-live` then shows the run with its dollars and the unknown session with its reason, and `cost-daily` the day's total.
`TestListHubs` passes a nil cache.

**ImpactSummary:** Two panels and a reader; `listHubs` and `readHub` change signature for three callers and two tests, `readAsking` for its one caller, and no other panel reads costs.
