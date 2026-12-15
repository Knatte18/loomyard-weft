# Card 11 — cost-per-run

**Create:**
- `plan:internal/reportengine#RunCost` -> `type RunCost struct`
- `plan:internal/reportengine#RunCostRow` -> `type RunCostRow struct`
- `plan:internal/reportengine#runCostOf` -> `func runCostOf(slug, tag string, usage shedrun.RunUsage, figures costRun) RunCost`
- `plan:internal/reportengine#runCostRows` -> `func runCostRows(sessions []shedrun.SessionUsageRecord) []RunCostRow`
- `plan:internal/reportengine#TestComputeCostPerRun` -> `func TestComputeCostPerRun(t *testing.T)`

**Edit:**
- `internal/reportengine#CostReport`
- `internal/reportengine#ComputeCost`

**Extends:**
- `internal/reportengine/doc.go`

**Uses:**
- `internal/reportengine#priceRun`
- `internal/reportengine#landedRunWith`
- `internal/reportengine#seedStartedAt`
- `internal/reportengine#entryAt`
- `internal/reportengine#usageFiles`
- `internal/reportengine#runText`
- `internal/reportengine#landedText`
- `plan:internal/reportengine#sessionRecordText`
- `internal/reportengine#world.pairBranch`

**After:**
- `10-cost-by-day`

**Intent:** Add to the cost report one row per landed run and per live run, with each run's cost by recipe row.

`CostReport` gains `Runs []RunCost` (`runs`), the landed runs newest first, and `Live []RunCost` (`live`), those of `CostOptions.Live` that have no archive tag in the window, highest known cost first.

A `RunCost` holds the slug, the archive tag, the recipe and profile of the run record and the tag's commit time as `Landed`.
A live run has no tag and no `Landed`.
It holds `CostUSD`, nil when any session's cost is unknown or it has none, as a cell's run figure is;
`KnownUSD`, the sum of its known session costs; `UnpricedSessions`; and `Hours`, nil when none is known.
`Sized` says the landed-size record exists, with `LinesAdded` and `LinesDeleted`.
The landed figures come from the `costRun` that `priceRun` already returns, so a run's dollars and hours agree with its cell's.
A live run has no hours.
A slug of `CostOptions.Live` whose archive tag is in the window is left out of `Live`, so the run shows once, under the landed runs.
A live run with no branch, usage directory or run record has a `RunCost` with no `Rows`, `KnownUSD` 0 and `CostUSD` nil.

`Rows` holds a `RunCostRow` per run row that spawned a session, in the order of each row's first session start:
its known cost, its unpriced sessions, its four token sums with an unknown count read as zero, and its session records by start.
A session with no row stands under an empty row name.

`lym report cost` does not print the new fields.
`doc.go`'s Cost section describes them.

`TestComputeCostPerRun`, `tier0`, runs `ComputeCost` over the in-memory repository:
two landed runs, one with an unknown session cost and sessions in two rows, one live branch,
and a live slug equal to the second landed run's, which `Live` leaves out.
The landed runs come from `landedRunWith` and their sessions from `sessionRecordText`, with rows, stamps and token counts of their own.
It compares the order, the dollars, the known sum, the hours, the lines and the rows' token sums with literals.
It adds under 0.1 seconds to a `tier0` run.

**ImpactSummary:** Additive fields on `CostReport`; its one caller, `lym report cost`, keeps its output.
