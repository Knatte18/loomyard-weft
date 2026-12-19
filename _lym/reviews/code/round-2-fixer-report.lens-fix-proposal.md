```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1, F9).

1. **LOW**, `_lym/landing/summary.md`, Design decisions: "The test runs at a task key only for a change that touches a tier5 `watch_paths` path, or under `--no-carry`".
   - The proposed "only" list leaves out two cases, so it states a bound the change does not hold.
   - Evidence: the same file, under "A tier can watch paths", says: "A change that cannot be read runs it whole, and so does `--no-carry` or a tier's `carry: false` at a key of those scopes."
   - An unreadable change, or `carry: false` on tier5, therefore also runs the test at a task key, whatever the change touches.
   - Dropping "only", or naming both cases, resolves it. `pattern/PATTERN-test-speed.md` has no "only", so it is not false in the same way.

F9: no finding. The format arguments line up (`%[1]s` key, `%[2]w` err, `%[3]s` full name), and the gate and vet run passed with them.

I made no tool calls and created no throwaway repositories.
