```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F4 change set against its sibling docs, callers and twins.

**Sets left unchecked:** none. I reran the searches for F1 (budget docs), F2 (pause limit) and F3/F4 (marker states and their readers), leaving out test files in the budget and marker-state searches.

**Findings**

1. **LOW** — `VerifyBudget.Limit` and the `NewVerifyGate` doc now leave farm pauses out of the budget, but the twin descriptions of the same setting do not.
   - `internal/darnengine/config.go:49`: "may run from its first check before the run's parent gets a notice".
   - `internal/darnengine/template.yaml:5`: "may run from its first check before the run's parent gets one notice".
   - `contracts/recipes/darn-recipe.yaml:121`: "sends the parent one notice once the gate has run past it".
   - `internal/loomshed/doc.go:67`: "once the gate has run past its limit".
   - All four now read as wall-clock time, farm pauses included.

2. **LOW** — F4 widened the `workLive` sentence in `readAgentActivity`'s doc, but its twin still says only a running verify.
   - `internal/dobbyengine/runnotice.go:126`: "workLive is true when that wait is work of the run itself: a running verify or a live gate process."
   - That field takes `readAgentActivity`'s answer, which also counts a verify waiting for a gate slot or for the farm.

3. **LOW** — the rewritten `workLive` line in `internal/battencli/wire.go` ("a verify in those states") has an unclear referent.
   - The states it means are named at the top of the doc comment.
   - The nearest sentence about a verify before it is "nor does a verify held by a pause", so "those states" reads as including or meaning the paused one, which the code excludes (`verifyMarker.State != verifytree.MarkerStatePaused`).

**Tool calls**
- grep for verify-budget wording plus `darn-recipe.yaml` lines 115–128: my context did not show the other places that describe the budget.
- grep for the four-hour limit and farm-wait wording: my context did not show whether other docs state the limit or the farm state.
- grep for marker states and verify-marker readers: my context did not show the full set of readers and their docs.

I created no throwaway repositories.
