```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, ran one concrete input through each, and checked the result.

## Per function or branch: the case run and the verdict

- **`sessionParts`, empty `Models`:** `{role:writer, model:opus, cost_usd:3}` gives one part `{opus, 3}`. Correct.
- **`sessionParts`, set `Models`, all priced:** `models [{opus,0.5},{sonnet,0.5}]` gives two parts. Correct, and both parts add up to the session's `cost_usd`.
- **`sessionParts`, set `Models`, top-level `cost_usd` null, one entry priced:** `models [{opus,0.5},{sonnet,null}]` is a real shape, because `fillFromTranscripts` sets the top-level cost only when `allPriced` holds (`internal/shedadapters/sessionusage.go:232`). The result:
  - the opus part is `{opus, 0.5}` and the sonnet part is `{sonnet, nil}`;
  - the role group gets $0.5 and counts one unpriced session;
  - `totalUSD` grows by 0.5.
  This contradicts the stated contract (finding 1).
- **`addRun`, no sessions:** nothing is added and no run is counted. Correct.
- **`addRun`, two sessions of one role in one run:** the role group's `runs` goes up once, because the `runGroups` set holds the tally pointer once. Correct.
- **`addRun`, a multi-model session with one unpriced part:**
  - the role group is marked unpriced once;
  - only the sonnet model group and the role-and-sonnet group are marked unpriced;
  - the opus groups stay priced.
  Correct as the comment states.
- **`addRun`, an empty role (`end.Role` can be empty, per `internal/shuttleengine/sessionend.go:13`):** it becomes the `""` role group. Correct in memory, but the JSON cannot name it (finding 3).
- **`addRun`, a session from the fallback path (no transcripts):** it is one part with `end.Model`, the spec's model and possibly `""`, at cost nil. Groups get `runs++` and `unpriced++` and $0. Arithmetic is correct; the effect on means is finding 2.
- **`tallyOf`:** absent key gives a new empty tally; present key gives the existing one. Correct.
- **`shares`, `runs == 0`:** this cannot happen. Every tally comes from `tallyOf` inside `addRun`, and `addRun` marks it in `runGroups` at once, so it always gets `runs &gt;= 1`. No division by zero.
- **`shares`, `totalUSD == 0` (no window spend, or every session unpriced):** `Share` is nil and renders as "no data". `CostUSD` and `MeanUSD` are 0 and render as `0.00`. Correct per the doc; finding 2 covers the mean.
- **`shares`, no groups:** returns `[]` (non-nil), so the JSON shows `[]` and the markdown `table` shows "no data". Correct.
- **`shares`, order:** keys are unique per map, so cost descending, then role, then model, is a total order and the output is deterministic. Correct.
- **Sum check:** every part adds to one group in each split and to `totalUSD` once, so each split's `CostUSD` adds up to `totalUSD` and its shares add up to 1. Correct.
- **`ComputeCost` wiring:** `addRun` runs exactly where `groups[key]` is appended. So it gets the same since filter, tag-name check, finding skips and landed check as the cells. An error return gives `CostReport{}`, but the caller discards the report on error. Correct.
- **`shareRows` and `nameOrNoData`:** the role table has 6 columns, the model table 6 and the role-and-model table 7, each matching its header. Nil share renders "no data"; 0.4167 renders `41.7%`. Correct.
- **The test's arithmetic:**
  - `r1` and `r2` both landed; `g1` (failed tapestry, $100) is left out.
  - `totalUSD` = 3 + 0.5 + 0.5 + 2 = 6.
  - By role: writer $5 over 2 runs; reviewer $1 over 2 runs with 1 unpriced.
  - By model: opus $3.5 over 1 run; sonnet $2.5 over 2 runs with 1 unpriced.
  The expected values match the code.

## Findings

1. **MEDIUM, consistency.**
   - Location: `internal/reportengine/costsplit.go:293-302`, with `internal/reportengine/doc.go:+392` and the `CostShare` comment at `costsplit.go:+242`.
   - Summary: some sessions are recorded with an unknown top-level `cost_usd` while some entries in their `models` list are priced. For such a session, the split adds the priced entries' dollars to the session's role group and to the window total, and also counts the session as unpriced.
   - Docs contradicted: `doc.go` says "A session of unknown cost adds no dollars". The `CostShare` comment says unpriced sessions "add nothing to CostUSD".
   - Side effect: the split's window total includes dollars from runs that the cells leave without a dollar figure (`cost.go` `priceRun`: the run's dollars are absent when "any session has an unknown cost").
   - Evidence: `sessionusage.go:221-237`, where the top-level cost is set only if `allPriced` but `Models` keeps the priced entries' costs.

2. **LOW, design.**
   - Location: `internal/reportengine/costsplit.go:358` (`MeanUSD: tally.costUSD / float64(tally.runs)`).
   - Summary: the split's mean per run divides known dollars by all runs in the group, including runs whose sessions in that group have unknown cost. Groups with unpriced sessions therefore show a mean that is too low, down to `0.00` for an all-fallback group such as a spec-model alias.
   - Contrast: the cells divide only by runs with known dollars (`cost.go:333`, `meanOf(usdSum, countHolding(runs, … run.usd != nil))`), so the two means of the same report disagree in method.
   - Evidence: `costsplit.go:358`, `cost.go:333`.

3. **LOW, design.**
   - Location: `internal/reportengine/costsplit.go:244-245` (`json:"role,omitempty"`, `json:"model,omitempty"`).
   - Summary: a group with an empty role (`SessionEnd.Role` is "empty when the spec named none") or an empty model (spec model "empty for the engine's default", on the fallback path) loses its key in the JSON.
   - Effect: a `by_role` entry with no `role` key, or a `by_role_model` entry with no `model` key, cannot be told apart from the other splits' shape or from a missing field. The markdown renders it as "no data", which is only clear because its column is fixed.
   - Evidence: `internal/shuttleengine/sessionend.go:13-16`, `costsplit.go:244-245`.

Throwaway repositories created: none.

Tool calls:
- One grep over `internal/reportengine` for `formatFigure`, `noData`, `table` and the cell `MeanUSD` computation. My context lacked the markdown helpers' definitions and the cell mean's denominator.
