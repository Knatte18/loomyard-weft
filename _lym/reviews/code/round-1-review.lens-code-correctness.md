```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. Check every function, branch and error path the diff adds or changes.

**Per function or branch**
- `cmd/lym/main.go` `newRoot`, root `Long`: the diff changes only a string literal and adds no branch or error path. The string is passed through to cobra unchanged. Correct.
- `internal/loomcli/cli.go` `loomVerbTexts`, `run` `Long`: the diff changes only a string literal and adds no branch or error path. Correct.
- `internal/loomcli/roundgate.go` file header: comment only, no code change. `gateCallSource` and `gateTiersLookup` are untouched.
- `internal/loomcli/wiring.go:660` comment on the `landingshed.LoadConfig` call: comment only, no code change.
- `internal/loomcli/wiring.go:1295` comment on why `Landing` is left unfilled in `wire()`: comment only. I traced the invariant it guards. `wire()` must not construct a landing producer, because construction opens fabric. Both `NewParentAlign` (`internal/landingshed/parentalign.go:82`→`newResolver`) and `NewFinalize` (`internal/landingshed/finalize.go:125`→`newResolver`) call `deps.OpenFabric()` at `internal/landingshed/deps.go:35`. The new comment names only `NewFinalize`.
- `internal/shedrecipe/recipe.go` `Env.Landing` field comment: comment only. I traced it against `landingRowDeps` (`internal/shedrecipe/entries_simple.go:36-50`). It copies `env.Landing`, sets `GateKey` and returns the copy, which `parentAlignEntry`, `finalizeEntry` and `prReviewEntry` each hand to their own constructor. The comment is accurate.
- `docs/overview.md`: prose, not code; outside this lens.

**Findings**
1. LOW, design. `internal/loomcli/wiring.go:1295`. The comment that says why `wire()` must not build landing producers names only `NewFinalize` as opening its fabric pair eagerly. `NewParentAlign` does too, through `newResolver`. A reader could conclude that building the ParentAlign row inside `wire()` is safe, and it is not. Evidence: `internal/landingshed/parentalign.go:103` (`newResolver(deps, "NewParentAlign")`) and `internal/landingshed/deps.go:35` (`fabricHandle, err := deps.OpenFabric()`).

The diff adds or changes no other function, branch or error path, so this lens has no further findings.

Tool calls: none.
