```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the comment changes made for F1–F5 (lens fix-code-correctness).

no findings

The change set is comment-only, so it has no changed branch, caller or added test to run. I checked each rewritten claim against the code and they hold:

- **F1:** the home rules match `updatePlaces`, `placeLocked` and the planner's `Overflowed`.
- **F2:** the value forms match `openMapEntryNode` and `setShapedValue`.
- **F3:** the last-rung claim matches `reentryFixer`.
- **F4:** the "known key" wording matches `unknownKeys`.
- **F5:** the parameters named match the layer operations' signatures.

No throwaway repository was created.

Tool calls:
- `grep` for `Overflowed` in `internal/kwinplace/plan.go`: the file does not exist. I needed the planner's rule, which my context lacked.
- `grep` for `Overflowed` across `internal/kwinplace` (found in `planner.go`): read how the planner sets it for a window with and without a home, which my context did not show.
