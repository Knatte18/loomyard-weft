```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the decision record's goal points.

**Per change**
- **C1:** `internal/dobbyengine/tasksetting.go:132-139` removes `LookupWindowPlacement`. Traces to G1, using the removal option the Idea offers.
- **C2:** `internal/dobbyengine/doc.go:337-340` drops `LookupWindowPlacement` from the list of per-task lookups and adds that `LookupWithSource` reads `beam.window_placement`. C1 forces this: without it the doc names a deleted symbol. The Seen section names this list (decision-record.md:13).
- **C3:** `internal/dobbyengine/tasksetting_test.go:64-66` and `:208-211` move the calls from `LookupWindowPlacement` to `LookupWithSource(chain, WindowPlacementKey)`. C1 forces this, since the old calls would no longer compile. See the note on the Idea below.

**Per decision** (decision record alone; there are no `Added after Discussion` entries, decision-record.md:1-31)
- **G1**, from the Seen section: the test-only-code check fails on `LookupWindowPlacement` (decision-record.md:4-13). C1 builds it, and C2 and C3 are the edits C1 forces.
- **Idea** (decision-record.md:17-18): remove the function with the tests that test only it, or give it a production caller. C1 takes the removal option.
  - The tests were retargeted, not deleted, so I checked whether they "test only it". They pin the chain-precedence and template behaviour of the `beam.window_placement` read, which lives in `LookupWithSource` (tasksetting.go:286-325). That path has two production readers: `reedcli/placewindowchild.go:202` and `hubgeom/beammodes.go:227`. So the tests do not test only the removed wrapper, and keeping them on the surviving function is in scope.
  - Removal also leaves the production-caller option nothing to build.

**Findings:** none.

No tool calls made; no throwaway repositories created.
