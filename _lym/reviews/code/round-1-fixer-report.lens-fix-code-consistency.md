```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings and the sets it had to cover.

**Sets left unchecked**
- F1: gated brokered runs. `brokerrun.go` and `strandbroker/rundir.go` say `APIError` and `DeathCause` are carried for ungated runs only. I did not find where a gated brokered run is recorded, so I don't know whether a gated brokered seat that ends on a stall keeps `DeathCause`.

**Findings**

1. **MEDIUM:** `internal/shedadapters/bouncer.go`, `result.Outcome == OutcomeDied || result.Outcome == OutcomeAPIError`. A judge whose model is rejected on a skill-load turn, or that hits the load API-error cap, now reads as a transient agent start instead of degrading.
   - `abandonLoad` returns `OutcomeAPIError` with `NotStarted` for both; `startup_test.go` around lines 2164 and 2235 pins this.
   - `judgeDiedError` takes its `NotStarted` branch and wraps `ErrNotStarted`, which `shedtransient.Class` maps to `TransientAgentStart`. The step loop would then re-step a rejected model.
   - The F7 proposal assumed a rejected model "reads as a plain death". That holds only for a mid-run rejection.
   - The other producers leave the same case "unrecognized", because it carries no `DeathCause`.

2. **LOW:** comments on the stall sentinel and its transient class still say the agent died, but the fix now wraps the sentinel for api-error ends too (multillm, burler, bouncer, webster).
   - `internal/shuttleengine/wait.go:255`, the `ErrAgentDiedOnAPIError` doc: "a run's agent died while its session stood stalled".
   - `internal/shedengine/transient.go:39`: "stalled on an error from its provider's API, and then died".
   - `internal/shedtransient/shedtransient.go:30` and `internal/shedtransient/doc.go:16`: "an agent death in an API-error stall".

3. **LOW:** `_lym/landing/summary.md`, the `## Tests` section, lists only the first four zero-retries rows. It omits the new rows for a later second stall, a send that never lands, a pause, a later wait, and output already on disk, and the rows for the seat-table, burler, bouncer and Webster callers.

Checked and consistent:
- The landing fixer and fix review treat an api-error end as they treat a died one (no report or no verdict).
- The bouncer seed call only warns on any outcome other than done.
- The `docs/overview.md` api-error list agrees with the code.

Tool calls, each for something my context lacked:
- grep for `OutcomeDied` and `OutcomeTimeout` consumers: callers the fixer had not opened.
- grep for api-error wording in code and docs: stale sibling comments and docs.
- read of `landingshed/fixerrun.go` and `fixreview.go`, plus a grep for outcome comparisons: unseen outcome switches.
- read of `brokered.go` and grep of `strandbroker/client.go`: whether a brokered result keeps `DeathCause`.
- read and grep of `loomcli/brokerrun.go`: where the brokered result is built.
- grep for `RunResult` builders in `loomcli`: looking for the gated recording path, which it did not show.

No throwaway repositories created.
