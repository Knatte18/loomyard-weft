```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun F1's search (every site that reads a place's kind from one target or from `JSONObject`) and check the fix covers each one.

- In `overview.go`, the only remaining `targets[0]` read is line 331, in `objectPlaceText`. It runs only when `place.object()` is true, meaning every target is JSON-object, so `targets[0]` is representative there.
- `place.object()` is read at lines 117, 122 and 317 and is now all-targets, so a mixed group renders as text everywhere. `placeReach` and `fileReach` each have a single caller, and both callers pass the new argument.
- The `JSONObject` reads in `target.go:164` and `:175` and in `render.go:117` and `:375` are worktree render and validation paths. They are outside the finding and the diff.
- A mixed group reached through a non-object place now ends its JSON-target reach after the first line. That matches the finding's fix.

Calls made (1 of 6):
1. `grep` for `targets[0]`, `.JSONObject`, `fileReach(`, `placeReach(` and `.object()` across `internal/heddleengine/*.go`. My context had only `overview.go`, so it could not show other readers of the target kind.

No throwaway repositories created.
