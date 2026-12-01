```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Sets I searched, and what each showed:
- **F1 and F8, callers of `StartCapture` and `SpawnRequest`:** the only constructors are `internal/driftcli/cli.go:214` (sets `QueueCap`) and `internal/loomcli/driftwiring.go:436` (leaves it zero, as the review asked). The only other caller is the `baseline.go:194` seam, so nothing else can receive `ErrChildQueued`.
- **F8, who registers or ends `RoleCapture`:** only `spawn.go` registers it, and `endChild` now uses `runproc.EndRecord`. Every other `end` caller (`End`, `EndSparing`, `EndRole`, `EndSubject`) goes through the `Record`-predicate helpers, which the fixer updated.
- **F4 and F5, `stuck_cause` and `gate-parent` sites:** the spec line, `PATTERN-shed-driver.md`, `darn-recipe.yaml:145` and the producers all agree. `driverules.go:365` (`lymClassOf`) returns `ClassGateAttempts` for `gate-attempts` and `ClassAgentFailure` for `session-timeout`, and returns `""` for `gate-parent`. The `gate-parent` case is handled earlier in `classOf` and `driverules.go:313`, so nothing is left uncovered.
- **F1, docs for the capture verb's result:** the `Long` help text is the only place that states when the verb returns, and the fixer updated it. `driftcli/doc.go`, `contracts/` and the other patterns hold no description of the verb's result states.

Calls made:
1. Grepped `StartCapture(` and `SpawnRequest{` in non-test Go, `session-timeout` across md, yaml and go, and "reads running" across the repo. I needed the caller set and the other places that list the `stuck_cause` values.
2. Grepped `RoleCapture`, `gate-parent` and `StuckGateParent` consumers, and `"state"` in `driftcli`. I needed the other consumers of the role and the cause, and the other values the result state can take.
3. Grepped `drift capture` in `contracts`, `pattern`, `driftcli/doc.go` and `clihelp`, and read `driverules.go:360-372`. I needed to find any other doc of the verb's result, and to see how `lymClassOf` treats `gate-parent`.

I created no throwaway repositories.
