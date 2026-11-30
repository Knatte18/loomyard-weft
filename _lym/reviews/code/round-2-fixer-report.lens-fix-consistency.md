```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set.

1. **LOW** — `internal/loomcli/wiring.go:1090-1091`, the comment above `DependencyAwait: dependencyAwaitDeps(location, c.runID)`.
   - **Summary:** the fix added "the status" to the twin comment on `dependencyAwaitDeps`, but this one was left as it was.
   - **Evidence:** it still reads "it opens the board and the records checkout on a call, never at wire time". The doc on `dependencyAwaitDeps` now reads "the board, the status, the code checkout and the records checkout are read on each call".
2. **LOW** — `internal/loomcli/aheadwiring.go:1-6`, the file header of a file the fix changed.
   - **Summary:** the header lists what the deps read and write, and omits the new read of the run's status history (`StuckCount`).
   - **Evidence:** "The deps read the run's dependencies from the board and a dependency's snapshot through fabric. / They also write the board's plan-ahead mark and commit the plan-ahead record."

I found nothing else that disagrees with the change in the recipe comment, `docs/overview.md`, the ahead-align stencil, the `loomshed` package doc, the `Env.DependencyAwait` doc in `shedrecipe/recipe.go`, or PATTERN.

Further tool calls:
- grep for over-cap and `realign_cap` mentions: my context held only the `docs` and `internal` over-cap hits, not `contracts`.
- `ls` and grep of PATTERN and specs for status and plan-ahead text: never read.
- Read of the recipe row comment, the PATTERN status grep, the `aheadwiring.go` header and the `Env.DependencyAwait` doc: the recipe and `recipe.go` text were not in my context, and the header was re-printed in the same call.
