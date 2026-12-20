```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix to `_lym/landing/summary.md` (finding F1) agrees with its surroundings.

Unchecked sets: none. F1 concerns a single site, and the whole file was already in context.

no findings

- The table's `329 / 329` after column matches the tier2 farm run's cost line.
- The single sentence about the branch tip replaces the description of the earlier tree, its failed assertion and the unrun fixed tree.
- The `## To check` section held only the clone-step item, which the passing run settles. `lym loom validate-description` accepted the file without it.
- No remaining line in the description refers to the removed text.

Further tool calls: none.
