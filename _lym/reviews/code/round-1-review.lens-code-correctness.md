```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

**Cases run, per function or branch**

- `unrecordedOpenIssues`, when `fabricengine.HubRepoURL` fails: the error comes back, nothing is read and the board is never loaded. Correct.
- `unrecordedOpenIssues`, when `hubissues.Open` fails: the error comes back. Correct.
- `unrecordedOpenIssues`, when `ReadOpenIssues` fails: the error comes back before the board loads. Before the change the board loaded first, but either way the caller gets the error and nothing is persisted. `listIntake` (`internal/dobbyengine/intake.go:209-227`) still records `ListedAt` and skips the `Failed` pruning, as it did before. Correct.
- `unrecordedOpenIssues`, ordering race: an issue recorded on the board while the GitHub read runs. Before, the board snapshot was taken before the read, so that issue was listed although recorded. Now the board loads after the read, so the issue is left out. The window between the board load and the agent start is the same as before. The reorder narrows the race and widens nothing. Correct.
- `unrecordedIssues`, with `reads` nil or empty: the loop runs zero times and the function returns `nil, nil`. `listIntake` handles a nil `issues`: `Failed` is pruned to empty and `trusted` is empty, which returns `true`, the same as before. Correct.
- `unrecordedIssues`, with an empty `boardDir`: `Store.Load` returns nil with no tasks (`internal/boardengine/store.go:209-211`), so every read is listed, as before. Correct.
- `unrecordedIssues`, when `Store.Load` fails: the error comes back and nothing is partly returned. Correct.
- `unrecordedIssues`, with an issue recorded by an import and one recorded by a fold: `RecordedIssues` (`internal/boardengine/intake.go:81-89`) keys on every task's `Issues`, so both are left out. Order follows `reads` and each issue keeps its `Untrusted` verdict. Correct, and the tier1 gate run passed.
- `unrecordedIssues`, with a duplicate number in `reads`: both copies are listed, which is unchanged behaviour. Correct.

**Findings**

None. Every path the diff adds or changes returns the right result, reports each error and leaves no partial state.

**Tool calls**

1. Read `boardengine` `Store.RecordedIssues`, `Store.Load` and `dobbyengine` `listIntake`: the manifest lacked the callee that builds the recorded set and the caller that consumes `List`'s result and error.

No throwaway repository was created.
