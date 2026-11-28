```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 change set.

1. **LOW**: `_lym/landing/summary.md`, `## Tests`, marked-key subtest bullet.
   - The bullet still lists only a target naming the package, `./...`, a refused unmatched target and the tier1 case.
   - The fix added rows to that subtest for the other target spellings, a pattern over a nested package (`./deep/...`), `-C nested`, the narrowed-call stderr line with and without a replaced `-run`, and the listing-failure refusal with targets.
   - The fixer updated the `TestWithTimeoutMin` bullet above it but not this one.

2. **LOW**: `internal/gatecli/only.go`, the comment in `withOnlyTests`: "The caller's own filter decides what runs, in the listed runs and the guard step alike."
   - The fix now states the opposite for a caller's `-run`: `narrowedLine` prints "the guard step's -run over those names replaces the caller's -run", and `doc.go` under Held tests says the same.
   - The comment concerns clearing `request.held`, but its wording contradicts the new text. `doc.go`'s Guard step section also says "`-run '^(<names>)$'` follows any words from `--`, so the guard's own pattern wins".
   - The sentence predates this round; the fix made the disagreement visible within the same file.

I made no further tool calls.
