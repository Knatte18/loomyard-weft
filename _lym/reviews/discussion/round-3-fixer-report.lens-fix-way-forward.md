```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward the fix added can be carried out from the state it names and makes progress.

Ways forward the fix introduced:
1. D1: "a flow above 6 s alone for its template build shrinks its registration instead of splitting."
2. D1: "A split flow's alone figure still holds its registration's build, since the first copier builds it." This is a statement of fact rather than a step, but it limits remedy 1.
3. D6: "D1's measured package figure, not the two bounds, holds the 12 s." This is unchanged in substance and leads to D1's package calls, which can be carried out.

Findings:

- **MEDIUM**, D1, "a flow above 6 s alone for its template build shrinks its registration instead of splitting": a task cannot tell when this step applies.
  D1's only measurement of a flow is its `--- PASS` line run alone with `-run`. That line holds the template build and the flow's steps together, and no call D1 or D11 prescribes separates the build from the steps. The review's own `fix` says as much: "Unverified: how long any registration's build takes alone, since no call in the record measures one."
  A task with a flow at 7 s alone has no way to know whether to split or to shrink. The step needs a measurement that isolates the build, such as timing a test that only copies the registration, or a rule that holds without one.

- **MEDIUM**, the same sentence: "shrinks its registration instead of splitting" can lead nowhere.
  D4 says a flow "copies a registered run template that holds every run its steps land … and adds no run through fabric while it runs", with "one registration per flow start state".
  A registration that already holds only the runs its flow lands cannot shrink unless the flow drops steps, and D2 and D4 fix those steps.
  The remedy that works is a split into flows over separate, smaller registrations. That is splitting, so "instead of splitting" is wrong.
  D1's existing split sentence ("each over its own template copy") is also ambiguous about whether the split flows share one registration or each get a new one. The new sentence assumes they share one, so the case that works, one registration per split flow, is described nowhere.

No throwaway repositories were created. I made no further tool calls; my context held the changed record, D4 and `internal/hubforge/template.go`.
