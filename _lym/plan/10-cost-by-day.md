# Card 10 — cost-by-day

**Create:**
- `plan:internal/reportengine#CostDay` -> `type CostDay struct`
- `plan:internal/reportengine#CostDayModel` -> `type CostDayModel struct`
- `plan:internal/reportengine#UnpricedSession` -> `type UnpricedSession struct`
- `plan:internal/reportengine#costDays` -> `type costDays struct`
- `plan:internal/reportengine#newCostDays` -> `func newCostDays(since time.Time) *costDays`
- `plan:internal/reportengine#costDays.addRun` -> `func (d *costDays) addRun(slug string, sessions []shedrun.SessionUsageRecord) (undated int)`
- `plan:internal/reportengine#costDays.days` -> `func (d *costDays) days() []CostDay`
- `plan:internal/reportengine#liveRun` -> `type liveRun struct`
- `plan:internal/reportengine#liveRuns` -> `func liveRuns(src Sources, live []string) ([]liveRun, []Finding, error)`
- `plan:internal/reportengine#sessionRecordText` -> `func sessionRecordText(t *testing.T, record shedrun.SessionUsageRecord) string`
- `plan:internal/reportengine#TestComputeCostByDayAndModel` -> `func TestComputeCostByDayAndModel(t *testing.T)`

**Edit:**
- `internal/reportengine#CostOptions`
- `internal/reportengine#CostReport`
- `internal/reportengine#ComputeCost`

**Extends:**
- `internal/reportengine/doc.go`

**Uses:**
- `internal/reportengine#sessionModels`
- `internal/reportengine#readRunUsage`
- `internal/reportengine#pairSlug`
- `internal/reportengine#world.pairBranch`
- `internal/reportengine#world.tagWith`
- `internal/reportengine#usageFiles`
- `internal/reportengine#motifRun`

**Intent:** Add to the cost report what every session cost per day and model, with the sessions of unknown cost apart.

`CostReport` gains `Days []CostDay` (`days`), `Unpriced []UnpricedSession` (`unpriced`) and `Undated int` (`undated`).
A `CostDay` holds its UTC date as `YYYY-MM-DD`, its known cost, one `CostDayModel` per model with that model's cost,
highest first and then by name, and `UnpricedSessions`.
Days come oldest first, and a day with no session is absent.
An `UnpricedSession` holds the run's slug, the day and the session's usage record, for a view that lists them by engine and model.

The aggregate covers every run whose usage reads, landed or not, since a cancelled run's sessions cost the same:
each archive tag in the window, before `ComputeCost`'s landed test drops any,
and the runs in flight named by the new `CostOptions.Live`, a list of slugs.
`liveRuns` reads the usage directory at the tip of each such slug's records branch in `src.Branches`;
a directory that does not decode is a finding, as it is for a tag.
A live slug with no branch in `src.Branches`, or whose branch holds no usage directory or no run record,
adds no session and no finding, and stays a live run at zero known cost.
A nil `Live` reads no branch.

A session falls on the day it ended, or started when its record has no end, and one dated before `Since` is left out.
A record with neither stamp has no day; `addRun` returns their count, which `Undated` sums over the runs.
It is no finding, since `lym report cost` prints the findings and their count, and `TestComputeCost`'s runs hold such records.
A session id already counted is skipped, since a pair's branch and its tag can hold the same record.
Each model of `sessionModels` adds its known cost under that model; a session with any model of unknown cost counts once in `UnpricedSessions`.
That list holds a session's forks already, so none is counted twice.

`lym report cost` prints the fields it names, so its output stays, and `RenderCostMarkdown` does not change.
`doc.go`'s Cost section describes the aggregate.

`TestComputeCostByDayAndModel`, `tier0`, runs `ComputeCost` over the package's in-memory repository:
two landed runs with sessions on two days, one of two models; a cancelled run; a live branch repeating one session id;
a session of unknown cost; one dated before the window; and one with no stamp.
`sessionRecordText`, a helper in `cost_test.go`, encodes a `shedrun.SessionUsageRecord`, so each session has its own id, row, stamps and token counts;
the helpers that stand there write one fixed id, which the id rule would skip.
The test compares the days, the models' costs, the unpriced counts, the unpriced list and `Undated` with literals.
It adds under 0.1 seconds to a `tier0` run.

**ImpactSummary:** Additive fields on `CostReport` and `CostOptions`; `lym report cost` is the one caller and keeps its output.
